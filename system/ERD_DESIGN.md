# 🗄️ ERD - THIẾT KẾ CƠ SỞ DỮ LIỆU

## Entity Relationship Diagram - Hệ thống Quản lý Đào tạo với AI Chatbot

---

## 📋 MỤC LỤC

1. [Tổng quan](#tổng-quan)
2. [ERD Diagram](#erd-diagram)
3. [Chi tiết các Entity](#chi-tiết-các-entity)
4. [Relationships](#relationships)
5. [Indexes & Constraints](#indexes--constraints)
6. [Database Schema SQL](#database-schema-sql)
7. [Data Dictionary](#data-dictionary)

---

## 🎯 TỔNG QUAN

### Mô tả
Cơ sở dữ liệu được thiết kế cho hệ thống quản lý đào tạo tích hợp AI Chatbot RAG, hỗ trợ:
- Quản lý người dùng (sinh viên, giảng viên, admin)
- Quản lý khóa học, lớp học, điểm số
- AI Chatbot với RAG system
- Lịch học, thông báo, đăng ký học phần

### Thống kê
- **Tổng số entities:** 18
- **Tổng số relationships:** 24
- **DBMS:** PostgreSQL 14+

---

## 🗺️ ERD DIAGRAM

### ERD Tổng quan (Mermaid)

```mermaid
erDiagram
    %% Core User Management
    USERS ||--o{ STUDENTS : "is-a"
    USERS ||--o{ TEACHERS : "is-a"
    USERS ||--o{ ADMINS : "is-a"
    USERS ||--o{ CHAT_SESSIONS : "creates"
    
    %% Academic Structure
    FACULTIES ||--o{ MAJORS : "contains"
    MAJORS ||--o{ STUDENTS : "enrolls"
    MAJORS ||--o{ COURSES : "offers"
    
    %% Course Management
    COURSES ||--o{ CLASSES : "has"
    COURSES ||--o{ COURSE_MATERIALS : "contains"
    TEACHERS ||--o{ CLASSES : "teaches"
    
    %% Enrollment & Grades
    STUDENTS ||--o{ ENROLLMENTS : "enrolls-in"
    CLASSES ||--o{ ENROLLMENTS : "has"
    ENROLLMENTS ||--o{ GRADES : "receives"
    
    %% Schedule
    CLASSES ||--o{ SCHEDULES : "has"
    CLASSES ||--o{ ATTENDANCE : "tracks"
    STUDENTS ||--o{ ATTENDANCE : "attends"
    
    %% Notifications
    USERS ||--o{ NOTIFICATIONS : "receives"
    
    %% AI Chatbot RAG
    CHAT_SESSIONS ||--o{ CHAT_MESSAGES : "contains"
    DOCUMENTS ||--o{ DOCUMENT_CHUNKS : "split-into"
    DOCUMENT_CHUNKS ||--o{ VECTOR_EMBEDDINGS : "has"
    CHAT_MESSAGES ||--o{ MESSAGE_CHUNKS : "references"
    MESSAGE_CHUNKS }o--|| DOCUMENT_CHUNKS : "links-to"

    %% Entity Definitions
    USERS {
        uuid user_id PK
        string username UK
        string email UK
        string password_hash
        enum role
        timestamp created_at
        timestamp last_login
    }
    
    STUDENTS {
        uuid student_id PK
        uuid user_id FK
        string student_code UK
        uuid major_id FK
        int admission_year
        enum status
    }
    
    TEACHERS {
        uuid teacher_id PK
        uuid user_id FK
        string teacher_code UK
        uuid faculty_id FK
        string title
    }
    
    FACULTIES {
        uuid faculty_id PK
        string faculty_name
        string faculty_code UK
    }
    
    MAJORS {
        uuid major_id PK
        uuid faculty_id FK
        string major_name
        string major_code UK
    }
    
    COURSES {
        uuid course_id PK
        string course_code UK
        string course_name
        int credits
        uuid major_id FK
        string description
    }
    
    CLASSES {
        uuid class_id PK
        uuid course_id FK
        uuid teacher_id FK
        string class_code UK
        string semester
        int max_students
        int enrolled_count
    }
    
    ENROLLMENTS {
        uuid enrollment_id PK
        uuid student_id FK
        uuid class_id FK
        timestamp enrolled_at
        enum status
    }
    
    GRADES {
        uuid grade_id PK
        uuid enrollment_id FK
        float midterm_score
        float final_score
        float total_score
        string letter_grade
    }
    
    SCHEDULES {
        uuid schedule_id PK
        uuid class_id FK
        enum day_of_week
        time start_time
        time end_time
        string room
    }
    
    ATTENDANCE {
        uuid attendance_id PK
        uuid student_id FK
        uuid class_id FK
        date attendance_date
        enum status
    }
    
    NOTIFICATIONS {
        uuid notification_id PK
        uuid user_id FK
        string title
        text content
        boolean is_read
        timestamp created_at
    }
    
    CHAT_SESSIONS {
        uuid session_id PK
        uuid user_id FK
        string title
        timestamp created_at
        timestamp updated_at
    }
    
    CHAT_MESSAGES {
        uuid message_id PK
        uuid session_id FK
        enum role
        text content
        jsonb metadata
        timestamp created_at
    }
    
    DOCUMENTS {
        uuid document_id PK
        string filename
        string file_path
        enum document_type
        timestamp uploaded_at
    }
    
    DOCUMENT_CHUNKS {
        uuid chunk_id PK
        uuid document_id FK
        text content
        int chunk_index
        jsonb metadata
    }
    
    VECTOR_EMBEDDINGS {
        uuid embedding_id PK
        uuid chunk_id FK
        vector embedding
        string model_name
    }
```

---

## 📊 CHI TIẾT CÁC ENTITY

### 1. USERS (Người dùng)

**Mô tả:** Bảng chính quản lý tất cả người dùng trong hệ thống.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| user_id | UUID | PRIMARY KEY | ID duy nhất |
| username | VARCHAR(50) | UNIQUE, NOT NULL | Tên đăng nhập |
| email | VARCHAR(100) | UNIQUE, NOT NULL | Email |
| password_hash | VARCHAR(255) | NOT NULL | Mật khẩu đã hash |
| full_name | VARCHAR(100) | NOT NULL | Họ và tên |
| phone | VARCHAR(20) | | Số điện thoại |
| avatar_url | TEXT | | URL ảnh đại diện |
| role | ENUM | NOT NULL | student/teacher/admin |
| is_active | BOOLEAN | DEFAULT TRUE | Trạng thái kích hoạt |
| created_at | TIMESTAMP | DEFAULT NOW() | Thời gian tạo |
| updated_at | TIMESTAMP | DEFAULT NOW() | Thời gian cập nhật |
| last_login | TIMESTAMP | | Lần đăng nhập cuối |

**Indexes:**
- PRIMARY KEY: `user_id`
- UNIQUE: `username`, `email`
- INDEX: `role`, `is_active`

---

### 2. STUDENTS (Sinh viên)

**Mô tả:** Thông tin chi tiết về sinh viên.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| student_id | UUID | PRIMARY KEY | ID duy nhất |
| user_id | UUID | FK → USERS, UNIQUE | Liên kết user |
| student_code | VARCHAR(20) | UNIQUE, NOT NULL | Mã sinh viên |
| major_id | UUID | FK → MAJORS | Ngành học |
| admission_year | INTEGER | NOT NULL | Năm nhập học |
| gpa | DECIMAL(3,2) | | GPA tích lũy |
| status | ENUM | DEFAULT 'active' | active/suspended/graduated |
| date_of_birth | DATE | | Ngày sinh |
| address | TEXT | | Địa chỉ |
| parent_phone | VARCHAR(20) | | SĐT phụ huynh |
| created_at | TIMESTAMP | DEFAULT NOW() | Thời gian tạo |

**Indexes:**
- PRIMARY KEY: `student_id`
- FOREIGN KEY: `user_id` → USERS(user_id)
- FOREIGN KEY: `major_id` → MAJORS(major_id)
- UNIQUE: `student_code`, `user_id`
- INDEX: `major_id`, `admission_year`, `status`

---

### 3. TEACHERS (Giảng viên)

**Mô tả:** Thông tin giảng viên.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| teacher_id | UUID | PRIMARY KEY | ID duy nhất |
| user_id | UUID | FK → USERS, UNIQUE | Liên kết user |
| teacher_code | VARCHAR(20) | UNIQUE, NOT NULL | Mã giảng viên |
| faculty_id | UUID | FK → FACULTIES | Khoa |
| title | VARCHAR(50) | | Học hàm (PGS, GS) |
| degree | VARCHAR(50) | | Học vị (TS, ThS) |
| specialization | TEXT | | Chuyên môn |
| office | VARCHAR(50) | | Phòng làm việc |
| created_at | TIMESTAMP | DEFAULT NOW() | Thời gian tạo |

**Indexes:**
- PRIMARY KEY: `teacher_id`
- FOREIGN KEY: `user_id` → USERS(user_id)
- FOREIGN KEY: `faculty_id` → FACULTIES(faculty_id)
- UNIQUE: `teacher_code`, `user_id`
- INDEX: `faculty_id`

---

### 4. ADMINS (Quản trị viên)

**Mô tả:** Thông tin admin hệ thống.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| admin_id | UUID | PRIMARY KEY | ID duy nhất |
| user_id | UUID | FK → USERS, UNIQUE | Liên kết user |
| admin_code | VARCHAR(20) | UNIQUE, NOT NULL | Mã admin |
| department | VARCHAR(100) | | Phòng ban |
| permissions | JSONB | | Quyền hạn |
| created_at | TIMESTAMP | DEFAULT NOW() | Thời gian tạo |

**Indexes:**
- PRIMARY KEY: `admin_id`
- FOREIGN KEY: `user_id` → USERS(user_id)
- UNIQUE: `admin_code`, `user_id`

---

### 5. FACULTIES (Khoa)

**Mô tả:** Các khoa trong trường.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| faculty_id | UUID | PRIMARY KEY | ID duy nhất |
| faculty_name | VARCHAR(200) | NOT NULL | Tên khoa |
| faculty_code | VARCHAR(20) | UNIQUE, NOT NULL | Mã khoa |
| description | TEXT | | Mô tả |
| established_year | INTEGER | | Năm thành lập |
| dean_id | UUID | FK → TEACHERS | Trưởng khoa |
| created_at | TIMESTAMP | DEFAULT NOW() | Thời gian tạo |

**Indexes:**
- PRIMARY KEY: `faculty_id`
- UNIQUE: `faculty_code`
- INDEX: `dean_id`

---

### 6. MAJORS (Ngành học)

**Mô tả:** Các ngành học thuộc khoa.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| major_id | UUID | PRIMARY KEY | ID duy nhất |
| faculty_id | UUID | FK → FACULTIES | Khoa quản lý |
| major_name | VARCHAR(200) | NOT NULL | Tên ngành |
| major_code | VARCHAR(20) | UNIQUE, NOT NULL | Mã ngành |
| description | TEXT | | Mô tả |
| duration_years | INTEGER | DEFAULT 4 | Thời gian đào tạo |
| total_credits | INTEGER | | Tổng số tín chỉ |
| created_at | TIMESTAMP | DEFAULT NOW() | Thời gian tạo |

**Indexes:**
- PRIMARY KEY: `major_id`
- FOREIGN KEY: `faculty_id` → FACULTIES(faculty_id)
- UNIQUE: `major_code`
- INDEX: `faculty_id`

---

### 7. COURSES (Học phần)

**Mô tả:** Các học phần/môn học.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| course_id | UUID | PRIMARY KEY | ID duy nhất |
| course_code | VARCHAR(20) | UNIQUE, NOT NULL | Mã học phần |
| course_name | VARCHAR(200) | NOT NULL | Tên học phần |
| credits | INTEGER | NOT NULL | Số tín chỉ |
| major_id | UUID | FK → MAJORS | Ngành đào tạo |
| description | TEXT | | Mô tả |
| prerequisites | JSONB | | Học phần tiên quyết |
| course_type | ENUM | | mandatory/elective |
| created_at | TIMESTAMP | DEFAULT NOW() | Thời gian tạo |

**Indexes:**
- PRIMARY KEY: `course_id`
- FOREIGN KEY: `major_id` → MAJORS(major_id)
- UNIQUE: `course_code`
- INDEX: `major_id`, `course_type`

---

### 8. CLASSES (Lớp học phần)

**Mô tả:** Các lớp học cụ thể.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| class_id | UUID | PRIMARY KEY | ID duy nhất |
| course_id | UUID | FK → COURSES | Học phần |
| teacher_id | UUID | FK → TEACHERS | Giảng viên |
| class_code | VARCHAR(30) | UNIQUE, NOT NULL | Mã lớp |
| semester | VARCHAR(20) | NOT NULL | Học kỳ (VD: 2024-1) |
| academic_year | VARCHAR(20) | NOT NULL | Năm học |
| max_students | INTEGER | DEFAULT 50 | Sĩ số tối đa |
| enrolled_count | INTEGER | DEFAULT 0 | Số SV đã đăng ký |
| status | ENUM | DEFAULT 'open' | open/closed/completed |
| start_date | DATE | | Ngày bắt đầu |
| end_date | DATE | | Ngày kết thúc |
| created_at | TIMESTAMP | DEFAULT NOW() | Thời gian tạo |

**Indexes:**
- PRIMARY KEY: `class_id`
- FOREIGN KEY: `course_id` → COURSES(course_id)
- FOREIGN KEY: `teacher_id` → TEACHERS(teacher_id)
- UNIQUE: `class_code`
- INDEX: `semester`, `status`, `course_id`, `teacher_id`

---

### 9. ENROLLMENTS (Đăng ký học phần)

**Mô tả:** Liên kết sinh viên với lớp học.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| enrollment_id | UUID | PRIMARY KEY | ID duy nhất |
| student_id | UUID | FK → STUDENTS | Sinh viên |
| class_id | UUID | FK → CLASSES | Lớp học |
| enrolled_at | TIMESTAMP | DEFAULT NOW() | Thời gian đăng ký |
| status | ENUM | DEFAULT 'enrolled' | enrolled/dropped/completed |
| dropped_at | TIMESTAMP | | Thời gian hủy |

**Indexes:**
- PRIMARY KEY: `enrollment_id`
- FOREIGN KEY: `student_id` → STUDENTS(student_id)
- FOREIGN KEY: `class_id` → CLASSES(class_id)
- UNIQUE: `(student_id, class_id)`
- INDEX: `student_id`, `class_id`, `status`

---

### 10. GRADES (Điểm số)

**Mô tả:** Điểm số của sinh viên.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| grade_id | UUID | PRIMARY KEY | ID duy nhất |
| enrollment_id | UUID | FK → ENROLLMENTS, UNIQUE | Đăng ký học |
| attendance_score | DECIMAL(4,2) | | Điểm chuyên cần (0-10) |
| assignment_score | DECIMAL(4,2) | | Điểm bài tập (0-10) |
| midterm_score | DECIMAL(4,2) | | Điểm giữa kỳ (0-10) |
| final_score | DECIMAL(4,2) | | Điểm cuối kỳ (0-10) |
| total_score | DECIMAL(4,2) | | Tổng điểm (0-10) |
| letter_grade | VARCHAR(5) | | Điểm chữ (A, B+, ...) |
| grade_4_scale | DECIMAL(3,2) | | Điểm hệ 4 |
| is_passed | BOOLEAN | | Đạt/Không đạt |
| graded_at | TIMESTAMP | | Thời gian chấm |
| graded_by | UUID | FK → TEACHERS | GV chấm điểm |

**Indexes:**
- PRIMARY KEY: `grade_id`
- FOREIGN KEY: `enrollment_id` → ENROLLMENTS(enrollment_id)
- UNIQUE: `enrollment_id`
- INDEX: `letter_grade`, `is_passed`

---

### 11. SCHEDULES (Lịch học)

**Mô tả:** Lịch học của các lớp.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| schedule_id | UUID | PRIMARY KEY | ID duy nhất |
| class_id | UUID | FK → CLASSES | Lớp học |
| day_of_week | ENUM | NOT NULL | monday-sunday |
| start_time | TIME | NOT NULL | Giờ bắt đầu |
| end_time | TIME | NOT NULL | Giờ kết thúc |
| room | VARCHAR(50) | | Phòng học |
| building | VARCHAR(50) | | Tòa nhà |
| created_at | TIMESTAMP | DEFAULT NOW() | Thời gian tạo |

**Indexes:**
- PRIMARY KEY: `schedule_id`
- FOREIGN KEY: `class_id` → CLASSES(class_id)
- INDEX: `class_id`, `day_of_week`

---

### 12. ATTENDANCE (Điểm danh)

**Mô tả:** Theo dõi điểm danh sinh viên.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| attendance_id | UUID | PRIMARY KEY | ID duy nhất |
| student_id | UUID | FK → STUDENTS | Sinh viên |
| class_id | UUID | FK → CLASSES | Lớp học |
| attendance_date | DATE | NOT NULL | Ngày điểm danh |
| status | ENUM | DEFAULT 'present' | present/absent/late/excused |
| note | TEXT | | Ghi chú |
| checked_at | TIMESTAMP | DEFAULT NOW() | Thời gian điểm danh |
| checked_by | UUID | FK → TEACHERS | GV điểm danh |

**Indexes:**
- PRIMARY KEY: `attendance_id`
- FOREIGN KEY: `student_id` → STUDENTS(student_id)
- FOREIGN KEY: `class_id` → CLASSES(class_id)
- UNIQUE: `(student_id, class_id, attendance_date)`
- INDEX: `student_id`, `class_id`, `attendance_date`, `status`

---

### 13. COURSE_MATERIALS (Tài liệu học tập)

**Mô tả:** Tài liệu cho từng học phần.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| material_id | UUID | PRIMARY KEY | ID duy nhất |
| course_id | UUID | FK → COURSES | Học phần |
| title | VARCHAR(200) | NOT NULL | Tiêu đề |
| description | TEXT | | Mô tả |
| file_url | TEXT | | URL file |
| file_type | VARCHAR(50) | | pdf/doc/video/link |
| uploaded_by | UUID | FK → TEACHERS | GV upload |
| uploaded_at | TIMESTAMP | DEFAULT NOW() | Thời gian upload |
| is_public | BOOLEAN | DEFAULT FALSE | Public/Private |

**Indexes:**
- PRIMARY KEY: `material_id`
- FOREIGN KEY: `course_id` → COURSES(course_id)
- INDEX: `course_id`, `file_type`, `is_public`

---

### 14. NOTIFICATIONS (Thông báo)

**Mô tả:** Thông báo cho người dùng.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| notification_id | UUID | PRIMARY KEY | ID duy nhất |
| user_id | UUID | FK → USERS | Người nhận |
| title | VARCHAR(200) | NOT NULL | Tiêu đề |
| content | TEXT | NOT NULL | Nội dung |
| notification_type | ENUM | | system/grade/schedule/announcement |
| is_read | BOOLEAN | DEFAULT FALSE | Đã đọc chưa |
| priority | ENUM | DEFAULT 'normal' | low/normal/high/urgent |
| created_at | TIMESTAMP | DEFAULT NOW() | Thời gian tạo |
| read_at | TIMESTAMP | | Thời gian đọc |

**Indexes:**
- PRIMARY KEY: `notification_id`
- FOREIGN KEY: `user_id` → USERS(user_id)
- INDEX: `user_id`, `is_read`, `notification_type`, `created_at`

---

### 15. CHAT_SESSIONS (Phiên chat)

**Mô tả:** Các phiên chat với AI Chatbot.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| session_id | UUID | PRIMARY KEY | ID duy nhất |
| user_id | UUID | FK → USERS | Người dùng |
| title | VARCHAR(200) | | Tiêu đề chat |
| is_active | BOOLEAN | DEFAULT TRUE | Đang hoạt động |
| created_at | TIMESTAMP | DEFAULT NOW() | Thời gian tạo |
| updated_at | TIMESTAMP | DEFAULT NOW() | Cập nhật cuối |
| metadata | JSONB | | Metadata |

**Indexes:**
- PRIMARY KEY: `session_id`
- FOREIGN KEY: `user_id` → USERS(user_id)
- INDEX: `user_id`, `is_active`, `created_at`

---

### 16. CHAT_MESSAGES (Tin nhắn chat)

**Mô tả:** Các tin nhắn trong phiên chat.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| message_id | UUID | PRIMARY KEY | ID duy nhất |
| session_id | UUID | FK → CHAT_SESSIONS | Phiên chat |
| role | ENUM | NOT NULL | user/assistant/system |
| content | TEXT | NOT NULL | Nội dung tin nhắn |
| tokens_used | INTEGER | | Số tokens sử dụng |
| model_name | VARCHAR(50) | | Model AI (gpt-4, gemini) |
| metadata | JSONB | | Metadata (sources, etc) |
| created_at | TIMESTAMP | DEFAULT NOW() | Thời gian gửi |

**Indexes:**
- PRIMARY KEY: `message_id`
- FOREIGN KEY: `session_id` → CHAT_SESSIONS(session_id)
- INDEX: `session_id`, `created_at`, `role`

---

### 17. DOCUMENTS (Tài liệu RAG)

**Mô tả:** Tài liệu cho RAG system.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| document_id | UUID | PRIMARY KEY | ID duy nhất |
| filename | VARCHAR(255) | NOT NULL | Tên file |
| file_path | TEXT | NOT NULL | Đường dẫn file |
| document_type | ENUM | | course_material/regulation/faq/syllabus |
| course_id | UUID | FK → COURSES | Học phần (nếu có) |
| file_size | BIGINT | | Kích thước (bytes) |
| mime_type | VARCHAR(100) | | MIME type |
| uploaded_by | UUID | FK → USERS | Người upload |
| uploaded_at | TIMESTAMP | DEFAULT NOW() | Thời gian upload |
| metadata | JSONB | | Metadata |

**Indexes:**
- PRIMARY KEY: `document_id`
- FOREIGN KEY: `course_id` → COURSES(course_id)
- INDEX: `document_type`, `course_id`, `uploaded_at`

---

### 18. DOCUMENT_CHUNKS (Phân đoạn tài liệu)

**Mô tả:** Các chunks của tài liệu cho RAG.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| chunk_id | UUID | PRIMARY KEY | ID duy nhất |
| document_id | UUID | FK → DOCUMENTS | Tài liệu gốc |
| content | TEXT | NOT NULL | Nội dung chunk |
| chunk_index | INTEGER | NOT NULL | Thứ tự chunk |
| start_char | INTEGER | | Vị trí bắt đầu |
| end_char | INTEGER | | Vị trí kết thúc |
| token_count | INTEGER | | Số tokens |
| metadata | JSONB | | Metadata (page, section) |
| created_at | TIMESTAMP | DEFAULT NOW() | Thời gian tạo |

**Indexes:**
- PRIMARY KEY: `chunk_id`
- FOREIGN KEY: `document_id` → DOCUMENTS(document_id)
- UNIQUE: `(document_id, chunk_index)`
- INDEX: `document_id`, `chunk_index`

---

### 19. VECTOR_EMBEDDINGS (Vector embeddings)

**Mô tả:** Vector embeddings cho semantic search.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| embedding_id | UUID | PRIMARY KEY | ID duy nhất |
| chunk_id | UUID | FK → DOCUMENT_CHUNKS, UNIQUE | Chunk liên kết |
| embedding | VECTOR(1536) | NOT NULL | Vector embedding |
| model_name | VARCHAR(100) | | Model embedding |
| created_at | TIMESTAMP | DEFAULT NOW() | Thời gian tạo |

**Indexes:**
- PRIMARY KEY: `embedding_id`
- FOREIGN KEY: `chunk_id` → DOCUMENT_CHUNKS(chunk_id)
- UNIQUE: `chunk_id`
- VECTOR INDEX: `embedding` (HNSW hoặc IVFFlat)

---

### 20. MESSAGE_CHUNKS (Liên kết message - chunks)

**Mô tả:** Liên kết tin nhắn với các chunks được sử dụng.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | UUID | PRIMARY KEY | ID duy nhất |
| message_id | UUID | FK → CHAT_MESSAGES | Tin nhắn |
| chunk_id | UUID | FK → DOCUMENT_CHUNKS | Chunk tham chiếu |
| relevance_score | DECIMAL(5,4) | | Điểm liên quan |
| created_at | TIMESTAMP | DEFAULT NOW() | Thời gian tạo |

**Indexes:**
- PRIMARY KEY: `id`
- FOREIGN KEY: `message_id` → CHAT_MESSAGES(message_id)
- FOREIGN KEY: `chunk_id` → DOCUMENT_CHUNKS(chunk_id)
- INDEX: `message_id`, `chunk_id`, `relevance_score`

---

## 🔗 RELATIONSHIPS

### Relationship Summary

```mermaid
graph LR
    U[USERS] -->|1:N| S[STUDENTS]
    U -->|1:N| T[TEACHERS]
    U -->|1:N| A[ADMINS]
    
    F[FACULTIES] -->|1:N| M[MAJORS]
    F -->|1:N| T
    M -->|1:N| S
    M -->|1:N| C[COURSES]
    
    C -->|1:N| CL[CLASSES]
    T -->|1:N| CL
    
    S -->|M:N| CL
    CL -->|1:N| E[ENROLLMENTS]
    E -->|1:1| G[GRADES]
    
    style U fill:#e3f2fd
    style S fill:#c8e6c9
    style T fill:#fff9c4
    style C fill:#ffccbc
```

### Chi tiết Relationships

| Relationship | Type | Description |
|-------------|------|-------------|
| USERS → STUDENTS | 1:1 | Một user có thể là sinh viên |
| USERS → TEACHERS | 1:1 | Một user có thể là giảng viên |
| USERS → ADMINS | 1:1 | Một user có thể là admin |
| FACULTIES → MAJORS | 1:N | Một khoa có nhiều ngành |
| MAJORS → STUDENTS | 1:N | Một ngành có nhiều sinh viên |
| MAJORS → COURSES | 1:N | Một ngành có nhiều học phần |
| COURSES → CLASSES | 1:N | Một học phần có nhiều lớp |
| TEACHERS → CLASSES | 1:N | Một GV dạy nhiều lớp |
| STUDENTS → ENROLLMENTS | 1:N | Một SV đăng ký nhiều lớp |
| CLASSES → ENROLLMENTS | 1:N | Một lớp có nhiều SV |
| ENROLLMENTS → GRADES | 1:1 | Một đăng ký có một bảng điểm |
| CLASSES → SCHEDULES | 1:N | Một lớp có nhiều lịch học |
| STUDENTS → ATTENDANCE | 1:N | Một SV có nhiều bản điểm danh |
| USERS → CHAT_SESSIONS | 1:N | Một user có nhiều phiên chat |
| CHAT_SESSIONS → CHAT_MESSAGES | 1:N | Một phiên có nhiều tin nhắn |
| DOCUMENTS → DOCUMENT_CHUNKS | 1:N | Một tài liệu có nhiều chunks |
| DOCUMENT_CHUNKS → VECTOR_EMBEDDINGS | 1:1 | Một chunk có một embedding |

---

## 🔐 INDEXES & CONSTRAINTS

### Primary Keys
Tất cả bảng đều sử dụng **UUID** làm PRIMARY KEY.

### Foreign Keys
- ON DELETE CASCADE: Xóa cha → xóa con
- ON DELETE SET NULL: Xóa cha → con = NULL
- ON DELETE RESTRICT: Không cho xóa cha nếu có con

### Unique Constraints
- `users.username`
- `users.email`
- `students.student_code`
- `teachers.teacher_code`
- `courses.course_code`
- `classes.class_code`
- `(enrollments.student_id, enrollments.class_id)`

### Check Constraints
```sql
-- GPA từ 0.0 đến 4.0
ALTER TABLE students ADD CONSTRAINT check_gpa 
  CHECK (gpa >= 0.0 AND gpa <= 4.0);

-- Điểm từ 0 đến 10
ALTER TABLE grades ADD CONSTRAINT check_scores 
  CHECK (
    (attendance_score IS NULL OR attendance_score BETWEEN 0 AND 10) AND
    (midterm_score IS NULL OR midterm_score BETWEEN 0 AND 10) AND
    (final_score IS NULL OR final_score BETWEEN 0 AND 10) AND
    (total_score IS NULL OR total_score BETWEEN 0 AND 10)
  );

-- Số SV đăng ký <= max_students
ALTER TABLE classes ADD CONSTRAINT check_enrollment 
  CHECK (enrolled_count <= max_students);

-- Thời gian kết thúc > bắt đầu
ALTER TABLE schedules ADD CONSTRAINT check_time 
  CHECK (end_time > start_time);
```

---

## 💾 DATABASE SCHEMA SQL

### Tạo Database

```sql
-- Create database
CREATE DATABASE education_management;

-- Connect to database
\c education_management;

-- Enable extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pgvector";  -- For vector search
CREATE EXTENSION IF NOT EXISTS "pg_trgm";   -- For text search
```

### Tạo Enums

```sql
-- User roles
CREATE TYPE user_role AS ENUM ('student', 'teacher', 'admin');

-- Student status
CREATE TYPE student_status AS ENUM ('active', 'suspended', 'graduated', 'dropped');

-- Course type
CREATE TYPE course_type AS ENUM ('mandatory', 'elective', 'general');

-- Class status
CREATE TYPE class_status AS ENUM ('open', 'closed', 'in_progress', 'completed');

-- Enrollment status
CREATE TYPE enrollment_status AS ENUM ('enrolled', 'dropped', 'completed', 'failed');

-- Attendance status
CREATE TYPE attendance_status AS ENUM ('present', 'absent', 'late', 'excused');

-- Notification type
CREATE TYPE notification_type AS ENUM ('system', 'grade', 'schedule', 'announcement', 'deadline');

-- Priority
CREATE TYPE priority_level AS ENUM ('low', 'normal', 'high', 'urgent');

-- Chat role
CREATE TYPE chat_role AS ENUM ('user', 'assistant', 'system');

-- Document type
CREATE TYPE document_type AS ENUM ('course_material', 'regulation', 'faq', 'syllabus', 'handbook');

-- Day of week
CREATE TYPE day_of_week AS ENUM ('monday', 'tuesday', 'wednesday', 'thursday', 'friday', 'saturday', 'sunday');
```

### Tạo Tables

```sql
-- 1. USERS
CREATE TABLE users (
    user_id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    full_name VARCHAR(100) NOT NULL,
    phone VARCHAR(20),
    avatar_url TEXT,
    role user_role NOT NULL,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP
);

CREATE INDEX idx_users_role ON users(role);
CREATE INDEX idx_users_is_active ON users(is_active);
CREATE INDEX idx_users_email ON users(email);

-- 2. FACULTIES
CREATE TABLE faculties (
    faculty_id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    faculty_name VARCHAR(200) NOT NULL,
    faculty_code VARCHAR(20) UNIQUE NOT NULL,
    description TEXT,
    established_year INTEGER,
    dean_id UUID,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 3. TEACHERS
CREATE TABLE teachers (
    teacher_id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID UNIQUE NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    teacher_code VARCHAR(20) UNIQUE NOT NULL,
    faculty_id UUID REFERENCES faculties(faculty_id) ON DELETE SET NULL,
    title VARCHAR(50),
    degree VARCHAR(50),
    specialization TEXT,
    office VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_teachers_user_id ON teachers(user_id);
CREATE INDEX idx_teachers_faculty_id ON teachers(faculty_id);

-- Add FK to faculties (circular reference)
ALTER TABLE faculties ADD CONSTRAINT fk_dean 
    FOREIGN KEY (dean_id) REFERENCES teachers(teacher_id) ON DELETE SET NULL;

-- 4. MAJORS
CREATE TABLE majors (
    major_id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    faculty_id UUID NOT NULL REFERENCES faculties(faculty_id) ON DELETE CASCADE,
    major_name VARCHAR(200) NOT NULL,
    major_code VARCHAR(20) UNIQUE NOT NULL,
    description TEXT,
    duration_years INTEGER DEFAULT 4,
    total_credits INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_majors_faculty_id ON majors(faculty_id);

-- 5. STUDENTS
CREATE TABLE students (
    student_id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID UNIQUE NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    student_code VARCHAR(20) UNIQUE NOT NULL,
    major_id UUID REFERENCES majors(major_id) ON DELETE SET NULL,
    admission_year INTEGER NOT NULL,
    gpa DECIMAL(3,2) CHECK (gpa >= 0.0 AND gpa <= 4.0),
    status student_status DEFAULT 'active',
    date_of_birth DATE,
    address TEXT,
    parent_phone VARCHAR(20),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_students_user_id ON students(user_id);
CREATE INDEX idx_students_major_id ON students(major_id);
CREATE INDEX idx_students_status ON students(status);
CREATE INDEX idx_students_admission_year ON students(admission_year);

-- 6. ADMINS
CREATE TABLE admins (
    admin_id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID UNIQUE NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    admin_code VARCHAR(20) UNIQUE NOT NULL,
    department VARCHAR(100),
    permissions JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_admins_user_id ON admins(user_id);

-- 7. COURSES
CREATE TABLE courses (
    course_id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    course_code VARCHAR(20) UNIQUE NOT NULL,
    course_name VARCHAR(200) NOT NULL,
    credits INTEGER NOT NULL CHECK (credits > 0),
    major_id UUID REFERENCES majors(major_id) ON DELETE SET NULL,
    description TEXT,
    prerequisites JSONB,
    course_type course_type DEFAULT 'elective',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_courses_major_id ON courses(major_id);
CREATE INDEX idx_courses_course_type ON courses(course_type);

-- 8. CLASSES
CREATE TABLE classes (
    class_id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    course_id UUID NOT NULL REFERENCES courses(course_id) ON DELETE CASCADE,
    teacher_id UUID REFERENCES teachers(teacher_id) ON DELETE SET NULL,
    class_code VARCHAR(30) UNIQUE NOT NULL,
    semester VARCHAR(20) NOT NULL,
    academic_year VARCHAR(20) NOT NULL,
    max_students INTEGER DEFAULT 50 CHECK (max_students > 0),
    enrolled_count INTEGER DEFAULT 0 CHECK (enrolled_count >= 0 AND enrolled_count <= max_students),
    status class_status DEFAULT 'open',
    start_date DATE,
    end_date DATE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_classes_course_id ON classes(course_id);
CREATE INDEX idx_classes_teacher_id ON classes(teacher_id);
CREATE INDEX idx_classes_semester ON classes(semester);
CREATE INDEX idx_classes_status ON classes(status);

-- 9. ENROLLMENTS
CREATE TABLE enrollments (
    enrollment_id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    student_id UUID NOT NULL REFERENCES students(student_id) ON DELETE CASCADE,
    class_id UUID NOT NULL REFERENCES classes(class_id) ON DELETE CASCADE,
    enrolled_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status enrollment_status DEFAULT 'enrolled',
    dropped_at TIMESTAMP,
    UNIQUE(student_id, class_id)
);

CREATE INDEX idx_enrollments_student_id ON enrollments(student_id);
CREATE INDEX idx_enrollments_class_id ON enrollments(class_id);
CREATE INDEX idx_enrollments_status ON enrollments(status);

-- 10. GRADES
CREATE TABLE grades (
    grade_id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    enrollment_id UUID UNIQUE NOT NULL REFERENCES enrollments(enrollment_id) ON DELETE CASCADE,
    attendance_score DECIMAL(4,2) CHECK (attendance_score >= 0 AND attendance_score <= 10),
    assignment_score DECIMAL(4,2) CHECK (assignment_score >= 0 AND assignment_score <= 10),
    midterm_score DECIMAL(4,2) CHECK (midterm_score >= 0 AND midterm_score <= 10),
    final_score DECIMAL(4,2) CHECK (final_score >= 0 AND final_score <= 10),
    total_score DECIMAL(4,2) CHECK (total_score >= 0 AND total_score <= 10),
    letter_grade VARCHAR(5),
    grade_4_scale DECIMAL(3,2),
    is_passed BOOLEAN,
    graded_at TIMESTAMP,
    graded_by UUID REFERENCES teachers(teacher_id) ON DELETE SET NULL
);

CREATE INDEX idx_grades_enrollment_id ON grades(enrollment_id);
CREATE INDEX idx_grades_letter_grade ON grades(letter_grade);
CREATE INDEX idx_grades_is_passed ON grades(is_passed);

-- 11. SCHEDULES
CREATE TABLE schedules (
    schedule_id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    class_id UUID NOT NULL REFERENCES classes(class_id) ON DELETE CASCADE,
    day_of_week day_of_week NOT NULL,
    start_time TIME NOT NULL,
    end_time TIME NOT NULL CHECK (end_time > start_time),
    room VARCHAR(50),
    building VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_schedules_class_id ON schedules(class_id);
CREATE INDEX idx_schedules_day_of_week ON schedules(day_of_week);

-- 12. ATTENDANCE
CREATE TABLE attendance (
    attendance_id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    student_id UUID NOT NULL REFERENCES students(student_id) ON DELETE CASCADE,
    class_id UUID NOT NULL REFERENCES classes(class_id) ON DELETE CASCADE,
    attendance_date DATE NOT NULL,
    status attendance_status DEFAULT 'present',
    note TEXT,
    checked_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    checked_by UUID REFERENCES teachers(teacher_id) ON DELETE SET NULL,
    UNIQUE(student_id, class_id, attendance_date)
);

CREATE INDEX idx_attendance_student_id ON attendance(student_id);
CREATE INDEX idx_attendance_class_id ON attendance(class_id);
CREATE INDEX idx_attendance_date ON attendance(attendance_date);
CREATE INDEX idx_attendance_status ON attendance(status);

-- 13. COURSE_MATERIALS
CREATE TABLE course_materials (
    material_id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    course_id UUID NOT NULL REFERENCES courses(course_id) ON DELETE CASCADE,
    title VARCHAR(200) NOT NULL,
    description TEXT,
    file_url TEXT,
    file_type VARCHAR(50),
    uploaded_by UUID REFERENCES teachers(teacher_id) ON DELETE SET NULL,
    uploaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_public BOOLEAN DEFAULT FALSE
);

CREATE INDEX idx_materials_course_id ON course_materials(course_id);
CREATE INDEX idx_materials_file_type ON course_materials(file_type);

-- 14. NOTIFICATIONS
CREATE TABLE notifications (
    notification_id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    title VARCHAR(200) NOT NULL,
    content TEXT NOT NULL,
    notification_type notification_type DEFAULT 'system',
    is_read BOOLEAN DEFAULT FALSE,
    priority priority_level DEFAULT 'normal',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    read_at TIMESTAMP
);

CREATE INDEX idx_notifications_user_id ON notifications(user_id);
CREATE INDEX idx_notifications_is_read ON notifications(is_read);
CREATE INDEX idx_notifications_type ON notifications(notification_type);
CREATE INDEX idx_notifications_created_at ON notifications(created_at DESC);

-- 15. CHAT_SESSIONS
CREATE TABLE chat_sessions (
    session_id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    title VARCHAR(200),
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    metadata JSONB
);

CREATE INDEX idx_chat_sessions_user_id ON chat_sessions(user_id);
CREATE INDEX idx_chat_sessions_is_active ON chat_sessions(is_active);
CREATE INDEX idx_chat_sessions_created_at ON chat_sessions(created_at DESC);

-- 16. CHAT_MESSAGES
CREATE TABLE chat_messages (
    message_id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    session_id UUID NOT NULL REFERENCES chat_sessions(session_id) ON DELETE CASCADE,
    role chat_role NOT NULL,
    content TEXT NOT NULL,
    tokens_used INTEGER,
    model_name VARCHAR(50),
    metadata JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_chat_messages_session_id ON chat_messages(session_id);
CREATE INDEX idx_chat_messages_created_at ON chat_messages(created_at);

-- 17. DOCUMENTS
CREATE TABLE documents (
    document_id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    filename VARCHAR(255) NOT NULL,
    file_path TEXT NOT NULL,
    document_type document_type NOT NULL,
    course_id UUID REFERENCES courses(course_id) ON DELETE SET NULL,
    file_size BIGINT,
    mime_type VARCHAR(100),
    uploaded_by UUID REFERENCES users(user_id) ON DELETE SET NULL,
    uploaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    metadata JSONB
);

CREATE INDEX idx_documents_document_type ON documents(document_type);
CREATE INDEX idx_documents_course_id ON documents(course_id);
CREATE INDEX idx_documents_uploaded_at ON documents(uploaded_at DESC);

-- 18. DOCUMENT_CHUNKS
CREATE TABLE document_chunks (
    chunk_id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    document_id UUID NOT NULL REFERENCES documents(document_id) ON DELETE CASCADE,
    content TEXT NOT NULL,
    chunk_index INTEGER NOT NULL,
    start_char INTEGER,
    end_char INTEGER,
    token_count INTEGER,
    metadata JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(document_id, chunk_index)
);

CREATE INDEX idx_chunks_document_id ON document_chunks(document_id);
CREATE INDEX idx_chunks_chunk_index ON document_chunks(chunk_index);

-- 19. VECTOR_EMBEDDINGS
CREATE TABLE vector_embeddings (
    embedding_id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    chunk_id UUID UNIQUE NOT NULL REFERENCES document_chunks(chunk_id) ON DELETE CASCADE,
    embedding VECTOR(1536) NOT NULL,
    model_name VARCHAR(100) DEFAULT 'text-embedding-ada-002',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Vector similarity search index (HNSW)
CREATE INDEX idx_embeddings_vector ON vector_embeddings 
    USING hnsw (embedding vector_cosine_ops);

-- Alternative: IVFFlat index (faster build, slower query)
-- CREATE INDEX idx_embeddings_vector ON vector_embeddings 
--     USING ivfflat (embedding vector_cosine_ops) WITH (lists = 100);

-- 20. MESSAGE_CHUNKS
CREATE TABLE message_chunks (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    message_id UUID NOT NULL REFERENCES chat_messages(message_id) ON DELETE CASCADE,
    chunk_id UUID NOT NULL REFERENCES document_chunks(chunk_id) ON DELETE CASCADE,
    relevance_score DECIMAL(5,4),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_message_chunks_message_id ON message_chunks(message_id);
CREATE INDEX idx_message_chunks_chunk_id ON message_chunks(chunk_id);
CREATE INDEX idx_message_chunks_relevance ON message_chunks(relevance_score DESC);
```

### Triggers (Auto-update)

```sql
-- Auto update updated_at timestamp
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER update_users_updated_at BEFORE UPDATE ON users
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_chat_sessions_updated_at BEFORE UPDATE ON chat_sessions
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

-- Auto increment enrolled_count in classes
CREATE OR REPLACE FUNCTION update_enrolled_count()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' AND NEW.status = 'enrolled' THEN
        UPDATE classes SET enrolled_count = enrolled_count + 1 
        WHERE class_id = NEW.class_id;
    ELSIF TG_OP = 'UPDATE' AND OLD.status = 'enrolled' AND NEW.status != 'enrolled' THEN
        UPDATE classes SET enrolled_count = enrolled_count - 1 
        WHERE class_id = NEW.class_id;
    ELSIF TG_OP = 'DELETE' AND OLD.status = 'enrolled' THEN
        UPDATE classes SET enrolled_count = enrolled_count - 1 
        WHERE class_id = OLD.class_id;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_enrolled_count AFTER INSERT OR UPDATE OR DELETE ON enrollments
    FOR EACH ROW EXECUTE FUNCTION update_enrolled_count();
```

---

## 📖 DATA DICTIONARY

### Enums Chi tiết

#### user_role
- `student`: Sinh viên
- `teacher`: Giảng viên
- `admin`: Quản trị viên

#### student_status
- `active`: Đang học
- `suspended`: Tạm ngưng
- `graduated`: Đã tốt nghiệp
- `dropped`: Thôi học

#### class_status
- `open`: Đang mở đăng ký
- `closed`: Đã đóng đăng ký
- `in_progress`: Đang diễn ra
- `completed`: Đã hoàn thành

#### attendance_status
- `present`: Có mặt
- `absent`: Vắng mặt
- `late`: Đi muộn
- `excused`: Vắng có phép

---

## 🎯 SAMPLE QUERIES

### Query 1: Lấy danh sách sinh viên trong lớp

```sql
SELECT 
    s.student_code,
    u.full_name,
    u.email,
    e.enrolled_at,
    e.status
FROM enrollments e
JOIN students s ON e.student_id = s.student_id
JOIN users u ON s.user_id = u.user_id
WHERE e.class_id = 'class_uuid_here'
    AND e.status = 'enrolled'
ORDER BY u.full_name;
```

### Query 2: Tính GPA của sinh viên

```sql
SELECT 
    s.student_code,
    u.full_name,
    ROUND(AVG(g.grade_4_scale), 2) as gpa,
    COUNT(g.grade_id) as courses_completed
FROM students s
JOIN users u ON s.user_id = u.user_id
JOIN enrollments e ON s.student_id = e.student_id
JOIN grades g ON e.enrollment_id = g.enrollment_id
WHERE s.student_id = 'student_uuid_here'
    AND g.is_passed = TRUE
GROUP BY s.student_code, u.full_name;
```

### Query 3: Lịch học của sinh viên theo tuần

```sql
SELECT 
    c.course_name,
    cl.class_code,
    t.full_name as teacher_name,
    sc.day_of_week,
    sc.start_time,
    sc.end_time,
    sc.room,
    sc.building
FROM enrollments e
JOIN classes cl ON e.class_id = cl.class_id
JOIN courses c ON cl.course_id = c.course_id
JOIN schedules sc ON cl.class_id = sc.class_id
JOIN teachers te ON cl.teacher_id = te.teacher_id
JOIN users t ON te.user_id = t.user_id
WHERE e.student_id = 'student_uuid_here'
    AND e.status = 'enrolled'
ORDER BY 
    CASE sc.day_of_week
        WHEN 'monday' THEN 1
        WHEN 'tuesday' THEN 2
        WHEN 'wednesday' THEN 3
        WHEN 'thursday' THEN 4
        WHEN 'friday' THEN 5
        WHEN 'saturday' THEN 6
        WHEN 'sunday' THEN 7
    END,
    sc.start_time;
```

### Query 4: Vector similarity search (RAG)

```sql
-- Tìm top 5 chunks liên quan nhất
SELECT 
    dc.content,
    d.filename,
    d.document_type,
    1 - (ve.embedding <=> '[vector_here]'::vector) as similarity
FROM vector_embeddings ve
JOIN document_chunks dc ON ve.chunk_id = dc.chunk_id
JOIN documents d ON dc.document_id = d.document_id
ORDER BY ve.embedding <=> '[vector_here]'::vector
LIMIT 5;
```

### Query 5: Thống kê điểm danh

```sql
SELECT 
    s.student_code,
    u.full_name,
    COUNT(CASE WHEN a.status = 'present' THEN 1 END) as present_count,
    COUNT(CASE WHEN a.status = 'absent' THEN 1 END) as absent_count,
    COUNT(CASE WHEN a.status = 'late' THEN 1 END) as late_count,
    ROUND(100.0 * COUNT(CASE WHEN a.status = 'present' THEN 1 END) / COUNT(*), 2) as attendance_rate
FROM students s
JOIN users u ON s.user_id = u.user_id
JOIN attendance a ON s.student_id = a.student_id
WHERE a.class_id = 'class_uuid_here'
GROUP BY s.student_code, u.full_name
ORDER BY attendance_rate DESC;
```

---

## 🔧 OPTIMIZATION

### Partitioning (cho bảng lớn)

```sql
-- Partition CHAT_MESSAGES theo tháng
CREATE TABLE chat_messages_2025_01 PARTITION OF chat_messages
    FOR VALUES FROM ('2025-01-01') TO ('2025-02-01');

CREATE TABLE chat_messages_2025_02 PARTITION OF chat_messages
    FOR VALUES FROM ('2025-02-01') TO ('2025-03-01');
```

### Materialized Views (cho query phức tạp)

```sql
-- View tính GPA sinh viên
CREATE MATERIALIZED VIEW student_gpa_view AS
SELECT 
    s.student_id,
    s.student_code,
    ROUND(AVG(g.grade_4_scale), 2) as gpa,
    COUNT(g.grade_id) as courses_completed
FROM students s
LEFT JOIN enrollments e ON s.student_id = e.student_id
LEFT JOIN grades g ON e.enrollment_id = g.enrollment_id
WHERE g.is_passed = TRUE
GROUP BY s.student_id, s.student_code;

-- Refresh view
REFRESH MATERIALIZED VIEW student_gpa_view;
```

---

## 📝 NOTES

### Vector Search Performance
- **HNSW Index:** Tốt cho accuracy, chậm hơn khi build
- **IVFFlat Index:** Nhanh hơn khi build, chậm hơn khi query
- Recommend: HNSW cho production

### Backup Strategy
```bash
# Full backup
pg_dump education_management > backup.sql

# Schema only
pg_dump -s education_management > schema.sql

# Data only
pg_dump -a education_management > data.sql
```

---

**Version:** 1.0  
**Ngày:** 03/11/2025  
**DBMS:** PostgreSQL 14+  
**Extensions:** uuid-ossp, pgvector, pg_trgm

