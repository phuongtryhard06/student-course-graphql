# Hệ thống tra cứu dữ liệu học tập bằng GraphQL (`student-course-graphql`)

> **Đề tài 19** — Cổng tra cứu dữ liệu học tập bằng GraphQL trên kiến trúc nhiều service (Microservices) sử dụng **GraphQL** làm tầng tổng hợp API và **gRPC** để giao tiếp nội bộ giữa các service.

---

## 1. Mô tả đề tài

Dự án xây dựng cổng tra cứu dữ liệu học tập bằng **GraphQL** trên kiến trúc phân tách nhiều service độc lập. **GraphQL API** đóng vai trò tầng tổng hợp dữ liệu từ **Student Service** và **Course Service** thông qua giao thức **gRPC**, cho phép phía client:

- Lựa chọn chính xác các trường dữ liệu (field) cần lấy, tránh dư thừa hoặc thiếu hụt dữ liệu.
- Thực hiện các truy vấn lồng nhau (nested query) và tổng hợp dữ liệu từ nhiều nguồn service độc lập trong một request duy nhất.
- Thực hiện lọc dữ liệu linh hoạt và cập nhật dữ liệu học tập qua mutation.

---

## 2. Kiến trúc hệ thống

Hệ thống tuân theo mô hình **API Gateway / Aggregator** kết hợp **Database per Service**, trong đó `Student Service` và `Course Service` chạy hoàn toàn độc lập, sở hữu cơ sở dữ liệu riêng và cung cấp gRPC contract cho `GraphQL API`.

```mermaid
flowchart TD
    Client["Client"] -->|HTTP POST /graphql| GraphQL["GraphQL API"]
    GraphQL -->|gRPC| StudentSvc["Student Service"]
    GraphQL -->|gRPC| CourseSvc["Course Service"]
    StudentSvc --> StudentDB[("Student DB")]
    CourseSvc --> CourseDB[("Course DB")]
```

```text
Client -> GraphQL API
             |               \
           gRPC             gRPC
             |                 \
      Student Service     Course Service
             |                 |
        Student DB         Course DB
```

### Vai trò các thành phần

| Thành phần | Trách nhiệm chính |
| --- | --- |
| **GraphQL API** | Cung cấp endpoint `POST /graphql`, định nghĩa GraphQL schema, điều phối truy vấn/mutation tới các service nội bộ qua gRPC, tổng hợp dữ liệu đa nguồn và ánh xạ lỗi nội bộ thành lỗi GraphQL chuẩn hóa. |
| **Student Service** | Service độc lập quản lý thông tin sinh viên và dữ liệu đăng ký học phần trên `Student DB`, cung cấp gRPC contract cho `GraphQL API`. |
| **Course Service** | Service độc lập quản lý danh mục học phần trên `Course DB`, cung cấp gRPC contract cho `GraphQL API`. |

---

## 3. Chức năng chính

1. **Tra cứu danh sách sinh viên và học phần** bằng GraphQL query.
2. **Truy vấn lồng nhau (Nested Query)**: Tra cứu thông tin chi tiết một sinh viên kèm danh sách các học phần liên quan.
3. **Lựa chọn trường linh hoạt (Field Selection)**: Cho phép client chỉ định chính xác các trường dữ liệu cần trả về.
4. **Lọc dữ liệu**: Hỗ trợ lọc theo **học kỳ** (`semester`), **học phần** (`courseId` / `courseCode`) hoặc **trạng thái** (`status`).
5. **Giao tiếp liên service qua gRPC**: `GraphQL API` gọi `Student Service` và `Course Service` thông qua gRPC contract để đọc và ghi dữ liệu.
6. **Cập nhật dữ liệu qua Mutation**: Cung cấp ít nhất một mutation cập nhật dữ liệu phù hợp với nghiệp vụ học tập (ví dụ: đăng ký học phần, cập nhật trạng thái đăng ký / điểm số, hoặc cập nhật thông tin sinh viên).
7. **Xử lý và ánh xạ lỗi nội bộ**: Bắt lỗi từ gRPC service nội bộ (như không tìm thấy dữ liệu, tham số không hợp lệ, service gián đoạn) và ánh xạ sang mã lỗi GraphQL phù hợp.
8. **Tổng hợp dữ liệu đa service**: Hỗ trợ ít nhất một truy vấn tổng hợp dữ liệu từ cả `Student Service` và `Course Service` trong cùng một kết quả trả về.

---

## 4. Đặc tả API tối thiểu

### 4.1. GraphQL Endpoint

```http
POST /graphql
Content-Type: application/json
```

### 4.2. GraphQL Schema (Định hướng tối thiểu)

Schema đảm bảo có tối thiểu các kiểu dữ liệu `Student`, `Course`, `Enrollment`, các `Query` tra cứu/lọc/tổng hợp và các `Mutation` cập nhật dữ liệu:

```graphql
enum EnrollmentStatus {
  ENROLLED
  COMPLETED
  DROPPED
}

type Student {
  id: ID!
  studentCode: String!
  fullName: String!
  email: String!
  major: String
  enrollments(
    semester: String
    courseId: ID
    status: EnrollmentStatus
  ): [Enrollment!]!
}

type Course {
  id: ID!
  courseCode: String!
  title: String!
  credits: Int!
  semester: String!
  instructor: String
}

type Enrollment {
  id: ID!
  studentId: ID!
  courseId: ID!
  semester: String!
  status: EnrollmentStatus!
  grade: Float
  course: Course
}

input EnrollmentFilter {
  semester: String
  courseId: ID
  status: EnrollmentStatus
}

input UpdateEnrollmentInput {
  enrollmentId: ID!
  status: EnrollmentStatus
  grade: Float
}

type Query {
  # Tra cứu danh sách sinh viên và học phần
  students(major: String): [Student!]!
  courses(semester: String, courseCode: String): [Course!]!

  # Tra cứu chi tiết một sinh viên kèm truy vấn lồng nhau sang học phần
  student(id: ID!): Student
  course(id: ID!): Course

  # Truy vấn tổng hợp dữ liệu đăng ký học tập kèm lọc theo học kỳ, học phần, trạng thái
  enrollments(studentId: ID, filter: EnrollmentFilter): [Enrollment!]!
}

type Mutation {
  # Cập nhật trạng thái hoặc điểm số đăng ký học phần
  updateEnrollment(input: UpdateEnrollmentInput!): Enrollment!
}
```

### 4.3. Contract gRPC giữa GraphQL API và các Service nội bộ

- **Student Service (`student.proto`)**
  - `GetStudent(GetStudentRequest) returns (StudentResponse)`
  - `ListStudents(ListStudentsRequest) returns (ListStudentsResponse)`
  - `ListEnrollments(ListEnrollmentsRequest) returns (ListEnrollmentsResponse)`
  - `UpdateEnrollment(UpdateEnrollmentRequest) returns (EnrollmentResponse)`
- **Course Service (`course.proto`)**
  - `GetCourse(GetCourseRequest) returns (CourseResponse)`
  - `ListCourses(ListCoursesRequest) returns (ListCoursesResponse)`
  - `GetCoursesByIds(GetCoursesByIdsRequest) returns (ListCoursesResponse)` *(hỗ trợ gom truy vấn khi tổng hợp dữ liệu)*

---

## 5. Ví dụ truy vấn & xử lý lỗi

### Truy vấn lồng nhau tổng hợp dữ liệu từ 2 service (có lọc & chọn field)

```graphql
query GetStudentLearningRecord($studentId: ID!, $semester: String) {
  student(id: $studentId) {
    studentCode
    fullName
    enrollments(semester: $semester, status: ENROLLED) {
      semester
      status
      grade
      course {
        courseCode
        title
        credits
      }
    }
  }
}
```

### Mutation cập nhật dữ liệu đăng ký học phần

```graphql
mutation CompleteCourse($input: UpdateEnrollmentInput!) {
  updateEnrollment(input: $input) {
    id
    status
    grade
    course {
      courseCode
      title
    }
  }
}
```

### Ánh xạ lỗi gRPC sang GraphQL Error

| gRPC Status Code | GraphQL `extensions.code` | Ý nghĩa |
| --- | --- | --- |
| `NOT_FOUND` | `NOT_FOUND` | Không tìm thấy sinh viên, học phần hoặc bản ghi đăng ký |
| `INVALID_ARGUMENT` | `BAD_USER_INPUT` | Dữ liệu đầu vào hoặc bộ lọc không hợp lệ |
| `ALREADY_EXISTS` | `CONFLICT` | Bản ghi đã tồn tại |
| `UNAVAILABLE` / `DEADLINE_EXCEEDED` | `SERVICE_UNAVAILABLE` | Service nội bộ tạm thời không phản hồi |
| `INTERNAL` | `INTERNAL_SERVER_ERROR` | Lỗi nội bộ hệ thống |

---

## 6. Lộ trình triển khai

- [x] Khởi tạo repository và tài liệu đặc tả đề tài (`README.md`)
- [ ] Thiết kế và định nghĩa Protobuf contracts cho `Student Service` và `Course Service`
- [ ] Triển khai `Student Service` cùng `Student DB` độc lập
- [ ] Triển khai `Course Service` cùng `Course DB` độc lập
- [ ] Triển khai `GraphQL API` (`POST /graphql`), bộ tổng hợp dữ liệu qua gRPC và xử lý ánh xạ lỗi
- [ ] Hoàn thiện kịch bản kiểm thử truy vấn lồng nhau, bộ lọc, mutation và xử lý lỗi
