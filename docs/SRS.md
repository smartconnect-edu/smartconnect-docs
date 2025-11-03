# ĐẶC TẢ YÊU CẦU PHẦN MỀM (SRS)
## HỆ THỐNG QUẢN LÝ ĐÀO TẠO THÔNG MINH - SMARTCONNECT

### THÔNG TIN TÀI LIỆU

| Thuộc tính | Giá trị |
|------------|---------|
| **Tên dự án** | Hệ thống Quản lý Đào tạo Thông minh (SmartConnect) |
| **Phiên bản** | 1.0 |
| **Ngày tạo** | 31/10/2025 |
| **Trạng thái** | Draft |

---

## MỤC LỤC

1. [Giới thiệu](#1-giới-thiệu)
2. [Mô tả tổng quan](#2-mô-tả-tổng-quan)
3. [Yêu cầu chức năng](#3-yêu-cầu-chức-năng)
4. [Yêu cầu phi chức năng](#4-yêu-cầu-phi-chức-năng)
5. [Yêu cầu giao diện](#5-yêu-cầu-giao-diện)
6. [Yêu cầu hệ thống](#6-yêu-cầu-hệ-thống)
7. [Phụ lục](#7-phụ-lục)

---

## 1. GIỚI THIỆU

### 1.1. Mục đích tài liệu
Tài liệu này mô tả chi tiết các yêu cầu chức năng và phi chức năng của Hệ thống Quản lý Đào tạo Thông minh (SmartConnect). Tài liệu phục vụ cho:
- Đội ngũ phát triển phần mềm
- Đội ngũ kiểm thử
- Khách hàng và stakeholders
- Đội ngũ vận hành

### 1.2. Phạm vi sản phẩm
SmartConnect là hệ thống quản lý đào tạo toàn diện với các tính năng:
- Portal sinh viên tự phục vụ
- Quản lý quy trình đào tạo
- AI Chatbot hỗ trợ thông minh
- Quản lý văn bản và thông báo
- Báo cáo và phân tích dữ liệu

### 1.3. Định nghĩa, từ viết tắt
- **SRS:** Software Requirements Specification
- **API:** Application Programming Interface
- **AI:** Artificial Intelligence
- **NLP:** Natural Language Processing
- **SSO:** Single Sign-On
- **CRUD:** Create, Read, Update, Delete
- **MVP:** Minimum Viable Product

### 1.4. Tài liệu tham khảo
- PROJECT_SCOPE.md - Phạm vi dự án
- WBS.md - Cấu trúc phân rá công việc
- ROADMAP.md - Lộ trình phát triển

---

## 2. MÔ TẢ TỔNG QUAN

### 2.1. Bối cảnh sản phẩm
SmartConnect được phát triển để:
- Thay thế quy trình giấy tờ thủ công
- Tự động hóa công tác quản lý đào tạo
- Cung cấp truy cập thông tin 24/7
- Nâng cao trải nghiệm sinh viên

### 2.2. Chức năng sản phẩm

#### Kiến trúc hệ thống (Architecture Diagram)

```mermaid
graph TB
    subgraph "Frontend Layer"
        A1[Student Portal<br/>React/Vue]
        A2[Teacher Portal<br/>React/Vue]
        A3[Admin Dashboard<br/>React/Vue]
    end
    
    subgraph "API Gateway"
        B[REST API Gateway<br/>FastAPI/Django]
    end
    
    subgraph "Backend Services"
        C1[Authentication Service]
        C2[Student Management]
        C3[Course Management]
        C4[Grade Management]
        C5[Notification Service]
        C6[Document Service]
    end
    
    subgraph "AI Services"
        D1[AI Chatbot Engine]
        D2[RAG System]
        D3[Vector Database<br/>ChromaDB/Pinecone]
        D4[LLM Service<br/>GPT-4/Gemini]
    end
    
    subgraph "Data Layer"
        E1[(PostgreSQL<br/>Main Database)]
        E2[(Redis<br/>Cache)]
        E3[File Storage<br/>S3/Local]
    end
    
    A1 --> B
    A2 --> B
    A3 --> B
    
    B --> C1
    B --> C2
    B --> C3
    B --> C4
    B --> C5
    B --> C6
    B --> D1
    
    D1 --> D2
    D2 --> D3
    D2 --> D4
    
    C1 --> E1
    C2 --> E1
    C3 --> E1
    C4 --> E1
    C5 --> E1
    C6 --> E1
    C6 --> E3
    
    C1 --> E2
    C2 --> E2
    
    style A1 fill:#e1f5fe
    style A2 fill:#e1f5fe
    style A3 fill:#e1f5fe
    style D1 fill:#fff9c4
    style D2 fill:#fff9c4
    style E1 fill:#f3e5f5
```

#### Text-based Architecture (cho Notion/PDF)

```
┌─────────────────────────────────────────┐
│      SmartConnect Platform              │
├─────────────────────────────────────────┤
│                                         │
│  ┌──────────────┐  ┌─────────────────┐ │
│  │   Portal     │  │  Admin Panel    │ │
│  │  Sinh viên   │  │                 │ │
│  └──────────────┘  └─────────────────┘ │
│                                         │
│  ┌──────────────────────────────────┐  │
│  │      AI Chatbot Engine           │  │
│  │  (NLP, Machine Learning)         │  │
│  └──────────────────────────────────┘  │
│                                         │
│  ┌──────────────────────────────────┐  │
│  │   Core Services Layer            │  │
│  │  - Quản lý đào tạo               │  │
│  │  - Quản lý điểm                  │  │
│  │  - Quản lý văn bản               │  │
│  │  - Thông báo                     │  │
│  └──────────────────────────────────┘  │
│                                         │
│  ┌──────────────────────────────────┐  │
│  │      Database Layer              │  │
│  └──────────────────────────────────┘  │
└─────────────────────────────────────────┘
```

### 2.3. Người dùng
- **Sinh viên:** 5,000 - 20,000 người
- **Giảng viên:** 300 - 1,000 người
- **Nhân viên phòng Đào tạo:** 10 - 50 người
- **Quản trị viên:** 2 - 5 người
- **Lãnh đạo:** 5 - 20 người

### 2.4. Ràng buộc
- Tuân thủ quy định bảo vệ dữ liệu cá nhân
- Tương thích với hạ tầng hiện tại
- Ngân sách và thời gian cố định
- Sử dụng công nghệ mã nguồn mở ưu tiên

### 2.5. Thiết kế Database (ERD)

```mermaid
erDiagram
    USERS ||--o{ STUDENTS : "is-a"
    USERS ||--o{ TEACHERS : "is-a"
    USERS ||--o{ ADMINS : "is-a"
    USERS {
        int user_id PK
        string username
        string password_hash
        string email
        string role
        datetime created_at
        datetime last_login
    }
    
    STUDENTS ||--o{ ENROLLMENTS : "enrolls"
    STUDENTS ||--o{ GRADES : "has"
    STUDENTS {
        int student_id PK
        int user_id FK
        string student_code
        string full_name
        date birth_date
        string phone
        string address
        int program_id FK
    }
    
    TEACHERS ||--o{ CLASSES : "teaches"
    TEACHERS {
        int teacher_id PK
        int user_id FK
        string teacher_code
        string full_name
        string department
        string email
        string phone
    }
    
    PROGRAMS ||--o{ COURSES : "contains"
    PROGRAMS ||--o{ STUDENTS : "enrolled-in"
    PROGRAMS {
        int program_id PK
        string program_code
        string program_name
        int duration_years
        string description
    }
    
    COURSES ||--o{ CLASSES : "has"
    COURSES {
        int course_id PK
        string course_code
        string course_name
        int credits
        int program_id FK
        string description
    }
    
    CLASSES ||--o{ ENROLLMENTS : "has"
    CLASSES ||--o{ SCHEDULES : "has"
    CLASSES {
        int class_id PK
        string class_code
        int course_id FK
        int teacher_id FK
        string semester
        int max_students
        int enrolled_count
    }
    
    ENROLLMENTS ||--o{ GRADES : "generates"
    ENROLLMENTS {
        int enrollment_id PK
        int student_id FK
        int class_id FK
        date enroll_date
        string status
    }
    
    GRADES {
        int grade_id PK
        int enrollment_id FK
        int student_id FK
        float midterm_score
        float final_score
        float total_score
        string letter_grade
        datetime updated_at
    }
    
    SCHEDULES {
        int schedule_id PK
        int class_id FK
        string day_of_week
        time start_time
        time end_time
        string room
        string building
    }
    
    NOTIFICATIONS ||--o{ USER_NOTIFICATIONS : "sent-to"
    NOTIFICATIONS {
        int notification_id PK
        string title
        text content
        string type
        datetime created_at
        int created_by FK
    }
    
    USER_NOTIFICATIONS {
        int user_notification_id PK
        int notification_id FK
        int user_id FK
        boolean is_read
        datetime read_at
    }
    
    DOCUMENTS {
        int document_id PK
        string doc_type
        string title
        text content
        string file_path
        datetime created_at
        int created_by FK
    }
    
    CHAT_SESSIONS ||--o{ CHAT_MESSAGES : "contains"
    CHAT_SESSIONS {
        int session_id PK
        int user_id FK
        datetime start_time
        datetime end_time
        string status
    }
    
    CHAT_MESSAGES {
        int message_id PK
        int session_id FK
        string sender_type
        text message_text
        text bot_response
        datetime timestamp
        float confidence_score
    }
```

---

## 3. YÊU CẦU CHỨC NĂNG

### 3.1. MODULE PORTAL SINH VIÊN

#### FR-01: Xác thực và Phân quyền

**FR-01.1: Đăng nhập**
- **Mô tả:** Sinh viên đăng nhập bằng mã sinh viên và mật khẩu
- **Input:** Mã sinh viên, Mật khẩu
- **Process:** 
  - Xác thực thông tin
  - Tạo session
  - Log hoạt động
- **Output:** Dashboard sinh viên hoặc thông báo lỗi
- **Priority:** High
- **Acceptance Criteria:**
  - Đăng nhập thành công với thông tin đúng
  - Thông báo lỗi rõ ràng khi sai
  - Khóa tài khoản sau 5 lần nhập sai

**FR-01.2: Đăng nhập SSO**
- **Mô tả:** Tích hợp đăng nhập đơn (Google, Microsoft)
- **Priority:** Medium

**FR-01.3: Quên mật khẩu**
- **Mô tả:** Đặt lại mật khẩu qua email
- **Priority:** High

**FR-01.4: Đăng xuất**
- **Mô tả:** Kết thúc phiên làm việc an toàn
- **Priority:** High

---

#### FR-02: Dashboard Sinh viên

**FR-02.1: Hiển thị thông tin tổng quan**
- **Mô tả:** Dashboard hiển thị thông tin quan trọng
- **Nội dung:**
  - Thông tin cá nhân
  - Lịch học tuần này
  - Lịch thi sắp tới
  - Thông báo mới
  - Điểm số gần nhất
  - Tiến độ học tập (%)
- **Priority:** High

**FR-02.2: Widget tùy chỉnh**
- **Mô tả:** Sinh viên tùy chỉnh dashboard
- **Priority:** Low

---

#### FR-03: Quản lý Thông tin Cá nhân

**FR-03.1: Xem thông tin**
- **Mô tả:** Hiển thị đầy đủ thông tin sinh viên
- **Dữ liệu:**
  - Họ tên, mã sinh viên
  - Ngày sinh, giới tính
  - Email, số điện thoại
  - Địa chỉ
  - Khóa học, ngành học
  - Lớp hành chính
- **Priority:** High

**FR-03.2: Cập nhật thông tin**
- **Mô tả:** Cho phép cập nhật thông tin cá nhân
- **Giới hạn:** Chỉ cập nhật email, SĐT, địa chỉ
- **Priority:** High

**FR-03.3: Đổi mật khẩu**
- **Mô tả:** Thay đổi mật khẩu
- **Yêu cầu:** Nhập mật khẩu cũ, xác nhận mật khẩu mới
- **Priority:** High

**FR-03.4: Upload ảnh đại diện**
- **Mô tả:** Upload và cắt ảnh đại diện
- **Priority:** Medium

---

#### FR-04: Đăng ký Môn học

**FR-04.1: Xem danh sách môn học mở**
- **Mô tả:** Hiển thị các môn học sinh viên có thể đăng ký
- **Bộ lọc:**
  - Theo học kỳ
  - Theo loại môn (bắt buộc, tự chọn)
  - Theo khoa
- **Thông tin hiển thị:**
  - Mã môn, tên môn
  - Số tín chỉ
  - Lịch học
  - Giảng viên
  - Số lượng còn nhận
- **Priority:** High

**FR-04.2: Đăng ký môn học**
- **Mô tả:** Đăng ký các môn học
- **Business Rules:**
  - Kiểm tra điều kiện tiên quyết
  - Kiểm tra trùng lịch
  - Kiểm tra số lượng tối đa
  - Kiểm tra số tín chỉ tối đa/học kỳ
- **Priority:** High

**FR-04.3: Hủy đăng ký**
- **Mô tả:** Hủy môn học đã đăng ký
- **Điều kiện:** Trong thời gian cho phép
- **Priority:** High

**FR-04.4: Xem danh sách đã đăng ký**
- **Mô tả:** Danh sách môn học đã đăng ký
- **Priority:** High

---

#### FR-05: Xem Điểm và Kết quả Học tập

**FR-05.1: Xem điểm theo học kỳ**
- **Mô tả:** Hiển thị điểm các môn
- **Thông tin:**
  - Mã môn, tên môn
  - Điểm thành phần (CC, GK, CK)
  - Điểm tổng kết
  - Điểm chữ, GPA
- **Priority:** High

**FR-05.2: Xem điểm tổng hợp**
- **Mô tả:** GPA tích lũy, xếp loại
- **Priority:** High

**FR-05.3: Xem bảng điểm tất cả học kỳ**
- **Mô tả:** Lịch sử điểm toàn bộ
- **Priority:** High

**FR-05.4: Xuất bảng điểm PDF**
- **Mô tả:** Tải bảng điểm định dạng PDF
- **Priority:** Medium

---

#### FR-06: Xem Lịch Học và Lịch Thi

**FR-06.1: Xem lịch học**
- **Mô tả:** Lịch học theo tuần/tháng
- **Hiển thị:**
  - Thời gian, địa điểm
  - Môn học, giảng viên
  - Ghi chú
- **Priority:** High

**FR-06.2: Xem lịch thi**
- **Mô tả:** Lịch thi chi tiết
- **Thông tin:**
  - Ngày, giờ thi
  - Phòng thi
  - Hình thức thi
  - Ghi chú quan trọng
- **Priority:** High

**FR-06.3: Export lịch**
- **Mô tả:** Xuất ra file iCal, PDF
- **Priority:** Low

---

#### FR-07: Quản lý Đơn từ và Yêu cầu

**FR-07.1: Nộp đơn trực tuyến**
- **Loại đơn:**
  - Xin nghỉ học
  - Xin giấy xác nhận sinh viên
  - Xin bảo lưu
  - Xin chuyển ngành
  - Khiếu nại điểm
- **Priority:** High

**FR-07.2: Theo dõi trạng thái đơn**
- **Trạng thái:**
  - Chờ duyệt
  - Đang xử lý
  - Đã phê duyệt
  - Từ chối
- **Priority:** High

**FR-07.3: Nhận kết quả xử lý**
- **Mô tả:** Thông báo kết quả qua email, push notification
- **Priority:** Medium

---

#### FR-08: Xem Thông báo và Tin tức

**FR-08.1: Danh sách thông báo**
- **Mô tả:** Hiển thị thông báo đào tạo
- **Sắp xếp:** Mới nhất trước
- **Priority:** High

**FR-08.2: Chi tiết thông báo**
- **Mô tả:** Nội dung đầy đủ thông báo
- **Priority:** High

**FR-08.3: Tìm kiếm thông báo**
- **Mô tả:** Tìm kiếm theo từ khóa, ngày
- **Priority:** Medium

**FR-08.4: Đánh dấu đã đọc**
- **Mô tả:** Quản lý trạng thái đọc
- **Priority:** Medium

---

### 3.2. MODULE AI CHATBOT

#### FR-09: AI Chatbot Thông minh

**FR-09.1: Giao diện Chat**
- **Mô tả:** Chatbox tương tác thời gian thực
- **Vị trí:** Widget góc phải màn hình
- **Priority:** High

**FR-09.2: Hỏi đáp tự động**
- **Chủ đề hỗ trợ:**
  - Quy trình đăng ký môn học
  - Tra cứu lịch thi, lịch học
  - Hướng dẫn tra cứu điểm
  - Quy chế đào tạo
  - Thông tin chương trình đào tạo
  - Văn bản, quy định
  - Thông báo mới nhất
  - FAQ thường gặp
- **Priority:** High

**FR-09.3: Xử lý ngôn ngữ tự nhiên**
- **Khả năng:**
  - Hiểu câu hỏi tiếng Việt tự nhiên
  - Phát hiện ý định (intent detection)
  - Trích xuất thông tin (entity extraction)
  - Xử lý câu hỏi không chuẩn
- **Priority:** High

**FR-09.4: Tra cứu văn bản**
- **Mô tả:** Tìm và trích xuất thông tin từ văn bản
- **Nguồn:**
  - Quy chế đào tạo
  - Quyết định, thông tư
  - Hướng dẫn, quy trình
- **Priority:** High

**FR-09.5: Contextual responses**
- **Mô tả:** Trả lời dựa trên ngữ cảnh hội thoại
- **Tính năng:**
  - Nhớ lịch sử chat
  - Xử lý follow-up questions
  - Cá nhân hóa theo người dùng
- **Priority:** Medium

**FR-09.6: Gợi ý câu hỏi**
- **Mô tả:** Đề xuất câu hỏi phổ biến
- **Priority:** Medium

**FR-09.7: Chuyển sang hỗ trợ người**
- **Mô tả:** Escalate khi chatbot không xử lý được
- **Priority:** Low

**FR-09.8: Đánh giá phản hồi**
- **Mô tả:** Thu thập feedback (👍👎)
- **Purpose:** Cải thiện model
- **Priority:** Medium

**FR-09.9: Đa ngôn ngữ**
- **Ngôn ngữ:** Tiếng Việt, Tiếng Anh
- **Priority:** Low

---

### 3.3. MODULE QUẢN LÝ ĐÀO TẠO (Admin)

#### FR-10: Quản lý Chương trình Đào tạo

**FR-10.1: CRUD chương trình đào tạo**
- **Thông tin:**
  - Tên chương trình
  - Ngành, chuyên ngành
  - Số tín chỉ yêu cầu
  - Thời gian đào tạo
  - Khối kiến thức
- **Priority:** High

**FR-10.2: Quản lý khung chương trình**
- **Mô tả:** Định nghĩa môn học theo học kỳ
- **Priority:** High

---

#### FR-11: Quản lý Môn học

**FR-11.1: CRUD môn học**
- **Thông tin:**
  - Mã môn, tên môn
  - Số tín chỉ
  - Môn tiên quyết
  - Môn học trước
  - Mô tả chi tiết
- **Priority:** High

**FR-11.2: Mở môn học theo học kỳ**
- **Mô tả:** Cấu hình môn mở đăng ký
- **Thông tin:**
  - Học kỳ, năm học
  - Giảng viên phụ trách
  - Lịch học
  - Phòng học
  - Số lượng tối đa
- **Priority:** High

---

#### FR-12: Quản lý Lớp học

**FR-12.1: Tạo lớp học**
- **Mô tả:** Tạo lớp cho môn học
- **Priority:** High

**FR-12.2: Phân công giảng viên**
- **Mô tả:** Gán giảng viên vào lớp
- **Priority:** High

**FR-12.3: Quản lý danh sách sinh viên**
- **Mô tả:** Xem, thêm, xóa sinh viên khỏi lớp
- **Priority:** High

---

#### FR-13: Quản lý Điểm

**FR-13.1: Nhập điểm**
- **Mô tả:** Giảng viên nhập điểm cho lớp
- **Loại điểm:**
  - Chuyên cần (CC)
  - Giữa kỳ (GK)
  - Cuối kỳ (CK)
- **Priority:** High

**FR-13.2: Chỉnh sửa điểm**
- **Điều kiện:** Trong thời gian cho phép
- **Priority:** High

**FR-13.3: Khóa điểm**
- **Mô tả:** Khóa điểm sau khi hoàn thành
- **Priority:** High

**FR-13.4: Duyệt điểm**
- **Mô tả:** Phòng đào tạo phê duyệt điểm
- **Priority:** High

---

#### FR-14: Quản lý Lịch Thi, Lịch học

**FR-14.1: Lập lịch thi**
- **Mô tả:** Tạo lịch thi cho học kỳ
- **Kiểm tra:**
  - Trùng phòng
  - Trùng sinh viên
  - Trùng giảng viên
- **Priority:** High

**FR-14.2: Lập lịch học**
- **Mô tả:** Sắp xếp lịch học các lớp
- **Priority:** High

---

### 3.4. MODULE QUẢN LÝ VĂN BẢN

#### FR-15: Quản lý Văn bản Đào tạo

**FR-15.1: Upload văn bản**
- **Định dạng:** PDF, DOCX, TXT
- **Thông tin:**
  - Số văn bản
  - Tên văn bản
  - Ngày ban hành
  - Cơ quan ban hành
  - Loại văn bản
  - File đính kèm
- **Priority:** High

**FR-15.2: Phân loại văn bản**
- **Danh mục:**
  - Quy chế đào tạo
  - Quyết định
  - Thông báo
  - Hướng dẫn
  - Biểu mẫu
- **Priority:** High

**FR-15.3: Gắn thẻ (tagging)**
- **Mô tả:** Tags để tìm kiếm dễ dàng
- **Priority:** Medium

**FR-15.4: Tìm kiếm văn bản**
- **Phương thức:**
  - Full-text search
  - Lọc theo loại, ngày
  - Tìm theo số văn bản
- **Priority:** High

**FR-15.5: Quản lý phiên bản**
- **Mô tả:** Lưu các phiên bản văn bản
- **Priority:** Low

**FR-15.6: Phân quyền truy cập**
- **Mô tả:** Quyền xem văn bản theo vai trò
- **Priority:** Medium

---

### 3.5. MODULE THÔNG BÁO & TIN TỨC

#### FR-16: Quản lý Thông báo

**FR-16.1: Tạo thông báo**
- **Thông tin:**
  - Tiêu đề
  - Nội dung
  - Đối tượng nhận (khóa, ngành, toàn bộ)
  - Độ ưu tiên (cao, bình thường)
  - Thời gian hiệu lực
- **Priority:** High

**FR-16.2: Đăng thông báo**
- **Mô tả:** Xuất bản thông báo
- **Kênh:**
  - Portal
  - Email
  - SMS (optional)
  - Push notification (optional)
- **Priority:** High

**FR-16.3: Sửa/Xóa thông báo**
- **Priority:** High

**FR-16.4: Thống kê xem thông báo**
- **Mô tả:** Số lượng người đã đọc
- **Priority:** Low

---

### 3.6. MODULE BÁO CÁO & PHÂN TÍCH

#### FR-17: Báo cáo Đào tạo

**FR-17.1: Báo cáo kết quả học tập**
- **Nội dung:**
  - Theo lớp, ngành, khóa
  - Phân bố điểm
  - Tỷ lệ đậu/rớt
  - GPA trung bình
- **Priority:** High

**FR-17.2: Báo cáo sinh viên**
- **Nội dung:**
  - Thống kê theo trạng thái
  - Theo ngành, khóa
  - Biểu đồ phân tích
- **Priority:** High

**FR-17.3: Báo cáo môn học**
- **Nội dung:**
  - Số lượng đăng ký
  - Kết quả môn học
- **Priority:** Medium

**FR-17.4: Dashboard tổng quan**
- **Widgets:**
  - Tổng sinh viên
  - Tổng lớp học
  - Tỷ lệ đăng ký
  - Biểu đồ xu hướng
- **Priority:** High

**FR-17.5: Xuất báo cáo**
- **Định dạng:** Excel, PDF
- **Priority:** High

---

### 3.7. MODULE QUẢN TRỊ HỆ THỐNG

#### FR-18: Quản lý Người dùng

**FR-18.1: CRUD người dùng**
- **Đối tượng:**
  - Sinh viên
  - Giảng viên
  - Nhân viên
  - Quản trị viên
- **Priority:** High

**FR-18.2: Phân quyền**
- **Vai trò:**
  - Super Admin
  - Admin Đào tạo
  - Giảng viên
  - Sinh viên
  - Viewer
- **Priority:** High

**FR-18.3: Khóa/Mở khóa tài khoản**
- **Priority:** High

**FR-18.4: Đặt lại mật khẩu**
- **Priority:** High

---

#### FR-19: Cấu hình Hệ thống

**FR-19.1: Cấu hình tham số**
- **Tham số:**
  - Thời gian đăng ký môn học
  - Số tín chỉ tối đa/học kỳ
  - Email server
  - SMS gateway
- **Priority:** Medium

**FR-19.2: Quản lý học kỳ, năm học**
- **Priority:** High

---

#### FR-20: Nhật ký Hệ thống

**FR-20.1: Ghi log hoạt động**
- **Nội dung:**
  - User actions
  - System events
  - Errors
- **Priority:** Medium

**FR-20.2: Xem và tra cứu log**
- **Priority:** Medium

---

#### FR-21: Sao lưu & Phục hồi

**FR-21.1: Sao lưu tự động**
- **Lịch:** Hàng ngày
- **Priority:** High

**FR-21.2: Sao lưu thủ công**
- **Priority:** High

**FR-21.3: Phục hồi dữ liệu**
- **Priority:** High

---

## 4. YÊU CẦU PHI CHỨC NĂNG

### 4.1. Hiệu năng (Performance)

**NFR-01: Thời gian phản hồi**
- Trang web tải trong < 3 giây
- API response time < 2 giây
- Chatbot phản hồi < 5 giây

**NFR-02: Khả năng mở rộng**
- Hỗ trợ 1,000 người dùng đồng thời (Phase 1)
- Hỗ trợ 10,000 người dùng đồng thời (Phase 2)

**NFR-03: Dung lượng**
- Database: 1TB ban đầu
- File storage: 500GB

---

### 4.2. Bảo mật (Security)

**NFR-04: Xác thực**
- Mật khẩu mã hóa (bcrypt, minimum 8 ký tự)
- Session timeout: 30 phút không hoạt động
- Hỗ trợ 2FA (optional)

**NFR-05: Phân quyền**
- Role-based access control (RBAC)
- Kiểm soát truy cập từng chức năng

**NFR-06: Mã hóa dữ liệu**
- HTTPS bắt buộc
- Dữ liệu nhạy cảm mã hóa trong DB

**NFR-07: Tuân thủ**
- OWASP Top 10
- GDPR/PDPA compliance

**NFR-08: Audit trail**
- Log tất cả thao tác quan trọng
- Lưu log tối thiểu 1 năm

---

### 4.3. Độ tin cậy (Reliability)

**NFR-09: Uptime**
- 99.5% availability
- Planned downtime: < 4 giờ/tháng

**NFR-10: Backup**
- Daily automatic backup
- Retention: 30 ngày

**NFR-11: Disaster recovery**
- RTO (Recovery Time Objective): < 4 giờ
- RPO (Recovery Point Objective): < 24 giờ

---

### 4.4. Khả năng sử dụng (Usability)

**NFR-12: Giao diện**
- Trực quan, dễ sử dụng
- Responsive design (mobile, tablet, desktop)
- Hỗ trợ các trình duyệt phổ biến

**NFR-13: Học tập**
- Người dùng mới học trong < 30 phút
- Có tutorial và hướng dẫn

**NFR-14: Accessibility**
- Tuân thủ WCAG 2.1 Level AA (nếu có thể)

---

### 4.5. Khả năng bảo trì (Maintainability)

**NFR-15: Code quality**
- Clean code, documented
- Code coverage > 70%

**NFR-16: Modularity**
- Kiến trúc microservices hoặc modular monolith
- Loose coupling, high cohesion

**NFR-17: Logging & Monitoring**
- Centralized logging
- Real-time monitoring dashboard

---

### 4.6. Tương thích (Compatibility)

**NFR-18: Trình duyệt**
- Chrome (latest 2 versions)
- Firefox (latest 2 versions)
- Safari (latest 2 versions)
- Edge (latest 2 versions)

**NFR-19: Thiết bị**
- Desktop: Windows, macOS, Linux
- Mobile: iOS 13+, Android 8+
- Tablet: iPad, Android tablets

**NFR-20: Tích hợp**
- RESTful API
- Webhook support
- Export data formats: JSON, CSV, Excel, PDF

---

### 4.7. Hiệu suất AI Chatbot

**NFR-21: Accuracy**
- Intent detection accuracy: ≥ 85%
- Response relevance: ≥ 80%

**NFR-22: Response time**
- Simple queries: < 2 giây
- Complex queries: < 5 giây

**NFR-23: Availability**
- 24/7 availability
- Fallback to FAQ khi service down

---

## 5. YÊU CẦU GIAO DIỆN

### 5.1. Giao diện Người dùng

**UI-01: Thiết kế hiện đại**
- Material Design hoặc tương tự
- Màu sắc chủ đạo: [Màu của trường]
- Typography rõ ràng, dễ đọc

**UI-02: Responsive**
- Mobile-first approach
- Breakpoints: 320px, 768px, 1024px, 1440px

**UI-03: Navigation**
- Menu sidebar hoặc top navbar
- Breadcrumb navigation
- Search global

**UI-04: Feedback**
- Loading indicators
- Success/Error messages rõ ràng
- Confirmation dialogs

---

### 5.2. Giao diện Chatbot

**UI-05: Chat widget**
- Floating button góc phải màn hình
- Expandable chat window
- Avatar và tên bot

**UI-06: Message UI**
- Phân biệt rõ tin nhắn người/bot
- Typing indicator
- Timestamp
- Quick reply buttons

---

### 5.3. API Interface

**API-01: RESTful API**
- Standard HTTP methods (GET, POST, PUT, DELETE)
- JSON request/response
- API versioning (/api/v1/...)

**API-02: Authentication**
- JWT tokens
- API keys cho external integrations

**API-03: Documentation**
- Swagger/OpenAPI documentation
- Example requests/responses

---

## 6. YÊU CẦU HỆ THỐNG

### 6.1. Phần cứng (Server)

**Môi trường Development:**
- CPU: 4 cores
- RAM: 8GB
- Storage: 100GB SSD

**Môi trường Production:**
- Application Server:
  - CPU: 8 cores
  - RAM: 16GB
  - Storage: 200GB SSD
- Database Server:
  - CPU: 8 cores
  - RAM: 32GB
  - Storage: 1TB SSD (RAID 10)
- AI Service Server:
  - CPU: 8 cores (hoặc GPU support)
  - RAM: 32GB
  - Storage: 500GB SSD

---

### 6.2. Phần mềm

**Backend:**
- Language: Python 3.10+ hoặc Node.js 18+
- Framework: Django/FastAPI hoặc Express/NestJS
- Web Server: Nginx hoặc Apache

**Frontend:**
- Framework: React 18+ hoặc Vue 3+
- Build Tool: Vite hoặc Webpack

**Database:**
- Primary DB: PostgreSQL 14+ hoặc MySQL 8+
- Cache: Redis 6+
- Search Engine: Elasticsearch 8+ (optional)

**AI/ML:**
- Framework: TensorFlow, PyTorch, hoặc Transformers
- NLP: spaCy, NLTK, hoặc Vietnamese NLP libraries
- Vector DB: Pinecone, Weaviate, hoặc pgvector

**DevOps:**
- Container: Docker
- Orchestration: Docker Compose hoặc Kubernetes
- CI/CD: GitHub Actions, GitLab CI, hoặc Jenkins

---

### 6.3. Phụ thuộc bên ngoài

**Email Service:**
- SMTP server hoặc SendGrid/AWS SES

**SMS Service (Optional):**
- Twilio, AWS SNS, hoặc local provider

**Storage:**
- Local filesystem hoặc S3-compatible storage

**AI Model:**
- Pre-trained Vietnamese language model
- Fine-tuned cho domain đào tạo

---

## 7. PHỤ LỤC

### 7.1. Glossary

- **Chương trình đào tạo:** Curriculum
- **Môn học:** Course/Subject
- **Lớp học:** Class
- **Học kỳ:** Semester
- **Tín chỉ:** Credit
- **GPA:** Grade Point Average
- **Điểm chuyên cần:** Attendance score
- **Điểm giữa kỳ:** Midterm score
- **Điểm cuối kỳ:** Final exam score

---

### 7.2. Use Case Diagram

```
┌─────────────────────────────────────────────────┐
│                                                 │
│   Sinh viên                   Giảng viên       │
│      │                            │             │
│      ├── Đăng nhập               ├── Nhập điểm │
│      ├── Xem điểm                ├── Xem lớp   │
│      ├── Đăng ký môn học         └── Xem lịch  │
│      ├── Chat với AI                           │
│      ├── Xem lịch học/thi                      │
│      └── Nộp đơn từ                            │
│                                                 │
│   Admin Đào tạo               Chatbot AI       │
│      │                            │             │
│      ├── Quản lý chương trình    ├── Trả lời   │
│      ├── Mở môn học              ├── Tra cứu   │
│      ├── Lập lịch thi            └── Học hỏi   │
│      ├── Quản lý văn bản                       │
│      └── Báo cáo thống kê                      │
│                                                 │
└─────────────────────────────────────────────────┘
```

---

### 7.3. Data Flow Diagram (Level 0)

```
┌──────────┐         ┌─────────────────┐         ┌──────────┐
│          │         │                 │         │          │
│ Sinh viên├────────►│  SmartConnect   │◄────────┤ Giảng    │
│          │         │     System      │         │  viên    │
└──────────┘         │                 │         └──────────┘
                     │   ┌─────────┐   │
                     │   │ AI Bot  │   │
                     │   └─────────┘   │
                     │                 │
┌──────────┐         │   ┌─────────┐   │         ┌──────────┐
│          │         │   │Database │   │         │          │
│  Admin   ├────────►│   └─────────┘   │◄────────┤ External │
│          │         │                 │         │ Systems  │
└──────────┘         └─────────────────┘         └──────────┘
```

---

### 7.4. Lịch sử Phiên bản

| Phiên bản | Ngày | Người thay đổi | Mô tả |
|-----------|------|----------------|-------|
| 1.0 | 31/10/2025 | [Tên] | Phiên bản khởi tạo |

---

### 7.5. Phê duyệt

| Vai trò | Họ tên | Chữ ký | Ngày |
|---------|--------|--------|------|
| Product Owner | | | |
| Technical Lead | | | |
| QA Lead | | | |
| Project Manager | | | |

---

**Kết thúc tài liệu SRS**

