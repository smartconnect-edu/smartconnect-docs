# LỘ TRÌNH PHÁT TRIỂN (ROADMAP)
## HỆ THỐNG QUẢN LÝ ĐÀO TẠO TÍCH HỢP AI CHATBOT RAG

### THÔNG TIN TÀI LIỆU

| Thuộc tính | Giá trị |
|------------|---------|
| **Tên dự án** | Hệ thống Quản lý Đào tạo tích hợp AI Chatbot RAG |
| **Phiên bản** | 1.0 |
| **Ngày tạo** | 31/10/2025 |
| **Thời gian thực hiện** | 3 tháng (11/2025 - 01/2026) |
| **Loại dự án** | Đồ án tốt nghiệp |

---

## MỤC TIÊU

Tài liệu này mô tả lộ trình phát triển hệ thống theo các giai đoạn, bao gồm:
- Kế hoạch thực hiện chi tiết theo thời gian
- Phân công công việc và phân bổ nguồn lực
- Các sản phẩm đầu ra của từng giai đoạn
- Tiêu chí đánh giá hoàn thành từng giai đoạn

---

## TỔNG QUAN ROADMAP

**Thời gian:** 3 tháng (12 tuần) - Tháng 11/2025 đến Tháng 01/2026

```
┌──────────────────────────────────────────────────────────────────────────┐
│                     TIMELINE TỔNG QUAN (12 TUẦN)                         │
└──────────────────────────────────────────────────────────────────────────┘

Tháng 11/2025              Tháng 12/2025              Tháng 01/2026
Tuần 1  2  3  4           Tuần 5  6  7  8           Tuần 9  10 11 12
├───┬───┬───┬───┐         ├───┬───┬───┬───┐         ├───┬───┬───┬───┐
│ PHÂN TÍCH  │ THIẾT KẾ   │  PHÁT TRIỂN   │ KIỂM THỬ  │ TRIỂN KHAI │
│   YÊU CẦU  │ HỆ THỐNG   │   HỆ THỐNG    │   & FIX   │  & BÁO CÁO │
└───┴───┴───┴───┘         └───┴───┴───┴───┘         └───┴───┴───┴───┘

  Giai đoạn 1               Giai đoạn 2              Giai đoạn 3
  Requirements              Development              Deployment
```

---

## CHI TIẾT CÁC GIAI ĐOẠN

### GIAI ĐOẠN 1: PHÂN TÍCH VÀ THIẾT KẾ
**Thời gian:** Tuần 1-4 (Tháng 11/2025)
**Tổng thời gian:** 4 tuần

---

#### TUẦN 1-2: PHÂN TÍCH YÊU CẦU VÀ LẬP KẾ HOẠCH

**Mục tiêu:**
- Thu thập và phân tích yêu cầu hệ thống
- Xác định phạm vi dự án
- Lập kế hoạch thực hiện

**Công việc thực hiện:**
- [ ] Nghiên cứu hệ thống quản lý đào tạo hiện tại
- [ ] Phỏng vấn người dùng (sinh viên, giảng viên, nhân viên)
- [ ] Xác định yêu cầu chức năng và phi chức năng
- [ ] Viết tài liệu đặc tả yêu cầu (SRS)
- [ ] Xác định phạm vi dự án (Project Scope)
- [ ] Lập kế hoạch chi tiết (WBS, Timeline)
- [ ] Cài đặt môi trường phát triển
- [ ] Khởi tạo Git repository

**Sản phẩm đầu ra:**
- Tài liệu Đặc tả Yêu cầu Phần mềm (SRS)
- Tài liệu Phạm vi Dự án (Project Scope)
- Tài liệu Use Case
- Lộ trình phát triển (Roadmap)
- Git repository

**Tiêu chí hoàn thành:**
- Tài liệu yêu cầu được phê duyệt
- Kế hoạch thực hiện được xác nhận
- Môi trường phát triển sẵn sàng

---

#### TUẦN 3-4: THIẾT KẾ HỆ THỐNG

**Mục tiêu:**
- Thiết kế kiến trúc hệ thống
- Thiết kế cơ sở dữ liệu
- Thiết kế giao diện người dùng
- Thiết kế kiến trúc AI Chatbot RAG

**Công việc thực hiện:**
- [ ] Thiết kế kiến trúc hệ thống tổng thể
- [ ] Thiết kế cơ sở dữ liệu (ERD)
- [ ] Thiết kế API (RESTful API)
- [ ] Thiết kế giao diện người dùng (UI/UX Wireframes)
- [ ] Thiết kế kiến trúc AI Chatbot RAG
  - Vector Database
  - Embedding Model
  - Retrieval Logic
  - LLM Integration
- [ ] Chuẩn bị tài liệu kiến thức cho chatbot
- [ ] Thiết kế luồng xử lý chính
- [ ] Lựa chọn công nghệ và framework

**Sản phẩm đầu ra:**
- Tài liệu Kiến trúc Hệ thống
- Sơ đồ Cơ sở dữ liệu (ERD)
- Tài liệu Thiết kế API
- Wireframes/Mockups giao diện
- Tài liệu Kiến trúc AI Chatbot
- Tài liệu Kiến thức (Knowledge Base Documents)

**Tiêu chí hoàn thành:**
- Thiết kế hệ thống được phê duyệt
- Cơ sở dữ liệu được kiểm tra tính toàn vẹn
- Giao diện được đánh giá khả thi
- Kiến trúc AI được xác định rõ ràng

---

### GIAI ĐOẠN 2: PHÁT TRIỂN HỆ THỐNG
**Thời gian:** Tuần 5-8 (Tháng 12/2025)
**Tổng thời gian:** 4 tuần

---

#### TUẦN 5-6: PHÁT TRIỂN MODULE CHÍNH

**Mục tiêu:**
- Xây dựng hạ tầng cơ bản
- Phát triển các module chính
- Xây dựng cơ sở dữ liệu

**Công việc thực hiện:**

**Backend:**
- [ ] Cài đặt project structure
- [ ] Triển khai xác thực và phân quyền (JWT, RBAC)
- [ ] Xây dựng module quản lý người dùng
- [ ] Phát triển API quản lý sinh viên
- [ ] Phát triển API quản lý môn học
- [ ] Phát triển API quản lý điểm
- [ ] Phát triển API quản lý lịch học
- [ ] Phát triển API thông báo

**Frontend:**
- [ ] Cài đặt project (React/Vue)
- [ ] Xây dựng component tái sử dụng
- [ ] Triển khai layout và navigation
- [ ] Xây dựng trang đăng nhập/đăng xuất
- [ ] Xây dựng dashboard sinh viên
- [ ] Xây dựng trang xem điểm
- [ ] Xây dựng trang xem lịch học
- [ ] Xây dựng trang thông tin cá nhân

**Database:**
- [ ] Triển khai schema database
- [ ] Tạo dữ liệu mẫu
- [ ] Viết migration scripts

**Sản phẩm đầu ra:**
- Hệ thống Backend API
- Giao diện Frontend cơ bản
- Cơ sở dữ liệu hoạt động
- Source code và documentation

**Tiêu chí hoàn thành:**
- Đăng nhập và xem thông tin cá nhân
- Xem điểm và lịch học
- Giao diện responsive
- API hoạt động ổn định

---

#### TUẦN 7-8: PHÁT TRIỂN AI CHATBOT RAG

**Mục tiêu:**
- Xây dựng hệ thống AI Chatbot với kiến trúc RAG
- Tích hợp chatbot vào hệ thống
- Hoàn thiện module quản trị

**Công việc thực hiện:**

**AI Chatbot RAG:**
- [ ] Xây dựng Vector Database (ChromaDB/Pinecone/Qdrant)
- [ ] Triển khai Embedding Model (OpenAI/sentence-transformers)
- [ ] Xây dựng Document Retrieval Logic
- [ ] Tích hợp LLM (OpenAI GPT/Google Gemini/Local LLM)
- [ ] Xây dựng Chatbot API Service
- [ ] Triển khai Context Management
- [ ] Xây dựng giao diện Chat Widget
- [ ] Lưu trữ lịch sử hội thoại
- [ ] Xử lý tiếng Việt

**Chức năng Chatbot:**
- [ ] Trả lời câu hỏi về quy chế đào tạo
- [ ] Hướng dẫn đăng ký môn học
- [ ] Tra cứu lịch thi, lịch học
- [ ] Giải thích điểm số
- [ ] Trả lời các câu hỏi thường gặp

**Module Quản trị:**
- [ ] Dashboard quản trị
- [ ] Quản lý người dùng (CRUD)
- [ ] Quản lý môn học
- [ ] Quản lý lớp học
- [ ] Nhập và chỉnh sửa điểm
- [ ] Quản lý thông báo

**Module Giảng viên:**
- [ ] Xem danh sách lớp học
- [ ] Nhập điểm sinh viên
- [ ] Xem danh sách sinh viên theo lớp

**Sản phẩm đầu ra:**
- AI Chatbot RAG hoạt động
- Module quản trị hoàn chỉnh
- Module giảng viên
- Tài liệu kiến thức cho chatbot
- Source code và documentation

**Tiêu chí hoàn thành:**
- Chatbot trả lời chính xác các câu hỏi
- Hệ thống RAG hoạt động ổn định
- Module quản trị đầy đủ chức năng
- Giao diện chatbot tích hợp vào hệ thống

---

### GIAI ĐOẠN 3: KIỂM THỬ VÀ TRIỂN KHAI
**Thời gian:** Tuần 9-12 (Tháng 01/2026)
**Tổng thời gian:** 4 tuần

---

#### TUẦN 9-10: KIỂM THỬ HỆ THỐNG

**Mục tiêu:**
- Kiểm thử toàn bộ hệ thống
- Phát hiện và sửa lỗi
- Tối ưu hiệu năng

**Công việc thực hiện:**

**Kiểm thử chức năng:**
- [ ] Kiểm thử module đăng nhập/phân quyền
- [ ] Kiểm thử module quản lý sinh viên
- [ ] Kiểm thử module quản lý môn học
- [ ] Kiểm thử module quản lý điểm
- [ ] Kiểm thử module lịch học
- [ ] Kiểm thử AI Chatbot
  - Độ chính xác câu trả lời
  - Thời gian phản hồi
  - Xử lý lỗi
- [ ] Kiểm thử module quản trị
- [ ] Kiểm thử module giảng viên

**Kiểm thử phi chức năng:**
- [ ] Kiểm thử hiệu năng (Performance Testing)
- [ ] Kiểm thử bảo mật (Security Testing)
- [ ] Kiểm thử giao diện (UI/UX Testing)
- [ ] Kiểm thử tương thích trình duyệt
- [ ] Kiểm thử responsive (mobile, tablet)

**Sửa lỗi:**
- [ ] Phân loại lỗi (critical, high, medium, low)
- [ ] Sửa lỗi critical và high
- [ ] Sửa lỗi medium (nếu có thời gian)
- [ ] Ghi nhận lỗi low để xử lý sau

**Tối ưu hóa:**
- [ ] Tối ưu hiệu năng API
- [ ] Tối ưu database queries
- [ ] Tối ưu giao diện người dùng
- [ ] Tối ưu AI Chatbot (accuracy, response time)

**Sản phẩm đầu ra:**
- Báo cáo kiểm thử
- Danh sách lỗi và trạng thái sửa
- Hệ thống đã được sửa lỗi
- Báo cáo hiệu năng

**Tiêu chí hoàn thành:**
- Không còn lỗi critical
- Lỗi high < 5
- Hiệu năng đạt yêu cầu
- Chatbot hoạt động ổn định

---

#### TUẦN 11: TRIỂN KHAI VÀ VIẾT TÀI LIỆU

**Mục tiêu:**
- Triển khai hệ thống lên môi trường production
- Viết tài liệu hướng dẫn sử dụng
- Chuẩn bị demo

**Công việc thực hiện:**

**Triển khai:**
- [ ] Chuẩn bị môi trường production
- [ ] Cấu hình server và database
- [ ] Deploy Backend API
- [ ] Deploy Frontend
- [ ] Deploy AI Chatbot Service
- [ ] Cấu hình domain và SSL
- [ ] Kiểm tra hệ thống sau deploy

**Viết tài liệu:**
- [ ] Tài liệu hướng dẫn sử dụng (User Manual)
  - Hướng dẫn cho sinh viên
  - Hướng dẫn cho giảng viên
  - Hướng dẫn cho nhân viên đào tạo
- [ ] Tài liệu kỹ thuật (Technical Documentation)
  - Kiến trúc hệ thống
  - API Documentation
  - Database Schema
  - Hướng dẫn cài đặt và triển khai
- [ ] Tài liệu AI Chatbot
  - Kiến trúc RAG
  - Cách thêm/sửa tài liệu kiến thức
  - Cách tối ưu chatbot

**Chuẩn bị Demo:**
- [ ] Chuẩn bị kịch bản demo
- [ ] Chuẩn bị dữ liệu demo
- [ ] Chuẩn bị slides thuyết trình
- [ ] Luyện tập demo

**Sản phẩm đầu ra:**
- Hệ thống production
- Tài liệu hướng dẫn sử dụng
- Tài liệu kỹ thuật
- Slides thuyết trình
- Video demo (nếu có)

**Tiêu chí hoàn thành:**
- Hệ thống hoạt động trên production
- Tài liệu đầy đủ và rõ ràng
- Sẵn sàng cho demo

---

#### TUẦN 12: BÁO CÁO VÀ NGHIỆM THU

**Mục tiêu:**
- Hoàn thiện báo cáo đồ án
- Chuẩn bị cho buổi bảo vệ
- Nghiệm thu sản phẩm

**Công việc thực hiện:**

**Viết báo cáo đồ án:**
- [ ] Chương 1: Tổng quan đề tài
  - Giới thiệu đề tài
  - Lý do chọn đề tài
  - Mục tiêu và phạm vi
  - Phương pháp nghiên cứu
- [ ] Chương 2: Cơ sở lý thuyết
  - Tổng quan về hệ thống quản lý đào tạo
  - Công nghệ RAG (Retrieval-Augmented Generation)
  - Các công nghệ sử dụng
- [ ] Chương 3: Phân tích và thiết kế
  - Phân tích yêu cầu
  - Thiết kế kiến trúc hệ thống
  - Thiết kế cơ sở dữ liệu
  - Thiết kế giao diện
  - Thiết kế AI Chatbot RAG
- [ ] Chương 4: Xây dựng hệ thống
  - Công nghệ và công cụ
  - Triển khai các module
  - Triển khai AI Chatbot RAG
  - Tích hợp hệ thống
- [ ] Chương 5: Kiểm thử và đánh giá
  - Kế hoạch kiểm thử
  - Kết quả kiểm thử
  - Đánh giá hệ thống
- [ ] Chương 6: Kết luận
  - Kết quả đạt được
  - Hạn chế
  - Hướng phát triển

**Chuẩn bị bảo vệ:**
- [ ] Chuẩn bị slides PowerPoint
- [ ] Chuẩn bị video demo
- [ ] Luyện tập thuyết trình
- [ ] Chuẩn bị câu hỏi dự kiến

**Hoàn thiện sản phẩm:**
- [ ] Kiểm tra lại toàn bộ hệ thống
- [ ] Hoàn thiện các tính năng còn thiếu (nếu có)
- [ ] Cập nhật tài liệu
- [ ] Chuẩn bị source code để nộp

**Sản phẩm đầu ra:**
- Báo cáo đồ án hoàn chỉnh
- Slides thuyết trình
- Video demo
- Source code
- Tài liệu hướng dẫn
- Hệ thống hoạt động

**Tiêu chí hoàn thành:**
- Báo cáo đạt yêu cầu khoa
- Slides rõ ràng, chuyên nghiệp
- Demo hoạt động tốt
- Sẵn sàng bảo vệ


---

## BIỂU ĐỒ GANTT

### Gantt Chart (Mermaid)

```mermaid
gantt
    title Lịch trình Dự án (12 tuần)
    dateFormat YYYY-MM-DD
    
    section Giai đoạn 1: Phân tích & Thiết kế
    Phân tích yêu cầu           :a1, 2025-11-03, 2w
    Thu thập tài liệu           :a2, 2025-11-03, 1w
    Xây dựng SRS & Use Case     :a3, 2025-11-10, 1w
    Thiết kế kiến trúc          :b1, 2025-11-17, 1w
    Thiết kế database (ERD)     :b2, 2025-11-17, 1w
    Thiết kế UI/UX              :b3, 2025-11-24, 1w
    Review thiết kế             :b4, 2025-11-24, 3d
    
    section Giai đoạn 2: Phát triển
    Setup project & database    :c1, 2025-12-01, 3d
    Backend API (Auth)          :c2, 2025-12-04, 1w
    Backend API (Core modules)  :c3, 2025-12-11, 1w
    Frontend (UI Components)    :c4, 2025-12-04, 1w
    Frontend Integration        :c5, 2025-12-11, 1w
    AI Chatbot - Nghiên cứu RAG :d1, 2025-12-15, 3d
    AI Chatbot - Vector DB      :d2, 2025-12-18, 4d
    AI Chatbot - LLM Integration:d3, 2025-12-22, 1w
    AI Chatbot - Testing        :d4, 2025-12-29, 3d
    
    section Giai đoạn 3: Kiểm thử & Triển khai
    Unit Testing                :e1, 2026-01-01, 1w
    Integration Testing         :e2, 2026-01-08, 1w
    Bug Fixing                  :e3, 2026-01-08, 1w
    Performance Optimization    :e4, 2026-01-15, 3d
    Deployment & Setup          :f1, 2026-01-18, 4d
    User Documentation          :f2, 2026-01-18, 4d
    Technical Documentation     :f3, 2026-01-22, 3d
    Báo cáo đồ án               :g1, 2026-01-25, 1w
    Chuẩn bị slides & demo      :g2, 2026-01-25, 1w
    Review & finalize           :g3, 2026-01-29, 3d
```

### Text-based Gantt (cho Notion/PDF)

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    BIỂU ĐỒ GANTT (12 TUẦN)                              │
└─────────────────────────────────────────────────────────────────────────┘

Công việc               Tuần 1  2  3  4  5  6  7  8  9 10 11 12
────────────────────────┼─────────────────────────────────────────

GIAI ĐOẠN 1: PHÂN TÍCH & THIẾT KẾ
  Phân tích yêu cầu     ████████
  Thiết kế hệ thống             ████████

GIAI ĐOẠN 2: PHÁT TRIỂN
  Module chính                        ████████
  AI Chatbot RAG                              ████████

GIAI ĐOẠN 3: KIỂM THỬ & TRIỂN KHAI
  Kiểm thử hệ thống                                   ████████
  Triển khai & Tài liệu                                       ████
  Báo cáo & Nghiệm thu                                            ████

────────────────────────┴─────────────────────────────────────────
                        T11         T12         T01
                       2025        2025        2026

Chú thích:
████  Thực hiện công việc
```

---

## QUY TRÌNH THỰC HIỆN DỰ ÁN

```mermaid
flowchart TD
    A[Bắt đầu dự án] --> B[Phân tích yêu cầu]
    B --> C{Yêu cầu rõ ràng?}
    C -->|Chưa rõ| B
    C -->|Rõ ràng| D[Thiết kế hệ thống]
    
    D --> E[Thiết kế kiến trúc]
    D --> F[Thiết kế Database]
    D --> G[Thiết kế UI/UX]
    
    E --> H[Review thiết kế]
    F --> H
    G --> H
    
    H --> I{Thiết kế OK?}
    I -->|Cần sửa| D
    I -->|OK| J[Phát triển Backend]
    
    J --> K[Phát triển Frontend]
    K --> L[Tích hợp Backend-Frontend]
    
    L --> M[Phát triển AI Chatbot]
    M --> N[Tích hợp RAG System]
    N --> O[Kiểm thử Chatbot]
    
    O --> P[Kiểm thử tổng thể]
    P --> Q{Có lỗi?}
    Q -->|Có| R[Sửa lỗi]
    R --> P
    Q -->|Không| S[Triển khai hệ thống]
    
    S --> T[Viết tài liệu]
    T --> U[Hoàn thiện báo cáo]
    U --> V[Chuẩn bị bảo vệ]
    V --> W[Kết thúc]
    
    style A fill:#e1f5e1
    style W fill:#ffe1e1
    style M fill:#fff4e1
    style P fill:#e1f0ff
```

---

## CÁC MỐC QUAN TRỌNG

### Timeline Diagram

```mermaid
timeline
    title Các mốc quan trọng của dự án
    
    section Tuần 1-2
        Phân tích yêu cầu : Tài liệu SRS
                          : Project Scope
                          : Use Case Specification
    
    section Tuần 3-4
        Thiết kế hệ thống : Kiến trúc hệ thống
                          : ERD Database
                          : API Design
                          : UI/UX Design
    
    section Tuần 5-6
        Phát triển Backend : REST APIs
                           : Database Setup
                           : Authentication
        Phát triển Frontend : React Components
                            : UI Integration
    
    section Tuần 7-8
        AI Chatbot RAG : Vector Database
                       : LLM Integration
                       : RAG Pipeline
                       : Testing
    
    section Tuần 9-10
        Kiểm thử : Unit Testing
                 : Integration Testing
                 : Bug Fixing
                 : Performance Tuning
    
    section Tuần 11
        Triển khai : Deployment
                   : Documentation
                   : User Guide
    
    section Tuần 12
        Hoàn thiện : Báo cáo đồ án
                   : Slides
                   : Video Demo
                   : Review
```

### Bảng tổng hợp

| STT | Giai đoạn | Thời gian | Kết quả chính |
|-----|-----------|-----------|---------------|
| 1 | Phân tích yêu cầu | Tuần 1-2 | Tài liệu SRS, Project Scope, Use Case |
| 2 | Thiết kế hệ thống | Tuần 3-4 | Kiến trúc, ERD, API Design, UI/UX Design |
| 3 | Phát triển module chính | Tuần 5-6 | Backend APIs, Frontend, Database |
| 4 | Phát triển AI Chatbot | Tuần 7-8 | RAG System, Chatbot Integration |
| 5 | Kiểm thử hệ thống | Tuần 9-10 | Bug fixes, Performance optimization |
| 6 | Triển khai | Tuần 11 | Production system, Documentation |
| 7 | Hoàn thiện báo cáo | Tuần 12 | Báo cáo đồ án, Slides, Video demo |

---

## KẾ HOẠCH PHÁT TRIỂN TÍNH NĂNG

### Giai đoạn 1: Các chức năng cơ bản (Tuần 5-6)

**Module sinh viên:**
- Đăng nhập/Đăng xuất
- Xem thông tin cá nhân
- Xem điểm
- Xem lịch học
- Xem thông báo

**Module giảng viên:**
- Đăng nhập
- Xem danh sách lớp
- Nhập điểm

**Module quản trị:**
- Quản lý người dùng
- Quản lý môn học
- Quản lý lớp học

### Giai đoạn 2: AI Chatbot RAG (Tuần 7-8)

**Chatbot:**
- Trả lời câu hỏi về quy chế
- Hướng dẫn đăng ký môn học
- Tra cứu lịch thi, lịch học
- Giải thích điểm số
- Trả lời FAQ

**Hệ thống RAG:**
- Vector Database
- Document Retrieval
- LLM Integration
- Context Management

### Giai đoạn 3: Hoàn thiện (Tuần 9-11)

**Tính năng bổ sung:**
- Quản lý thông báo
- Báo cáo thống kê
- Xuất file (PDF/Excel)
- Tối ưu hiệu năng
- Tối ưu giao diện

---

## RỦI RO VÀ GIẢI PHÁP

### Các rủi ro chính

| Rủi ro | Mức độ | Giải pháp |
|--------|---------|-----------|
| AI Chatbot không chính xác | Cao | Sử dụng LLM có sẵn, chuẩn bị dataset tốt |
| Thiếu kinh nghiệm về RAG | Cao | Nghiên cứu trước, tham khảo tài liệu |
| Quá tải công việc | Trung bình | Ưu tiên chức năng quan trọng |
| Lỗi kỹ thuật phức tạp | Trung bình | Dự phòng thời gian, tìm hỗ trợ |
| Chậm tiến độ | Trung bình | Theo dõi tiến độ hàng tuần |

### Biện pháp giảm thiểu
- Lập kế hoạch chi tiết và theo dõi tiến độ
- Tập trung vào các chức năng cốt lõi
- Sử dụng công nghệ và thư viện có sẵn
- Tìm kiếm hỗ trợ khi gặp khó khăn
- Dự phòng thời gian cho việc sửa lỗi

---

## TIÊU CHÍ ĐÁNH GIÁ THÀNH CÔNG

### Tiêu chí hoàn thành dự án
- Hoàn thành đúng thời hạn (12 tuần)
- Đầy đủ chức năng theo yêu cầu
- Không có lỗi nghiêm trọng
- Tài liệu đầy đủ và rõ ràng

### Tiêu chí kỹ thuật
- Hệ thống hoạt động ổn định
- AI Chatbot trả lời chính xác ≥ 80%
- Thời gian phản hồi API < 2 giây
- Giao diện responsive trên các thiết bị
- Code có cấu trúc rõ ràng, dễ bảo trì

### Tiêu chí đánh giá đồ án
- Báo cáo đúng quy định khoa
- Demo thuyết phục
- Trả lời câu hỏi hội đồng
- Thể hiện hiểu biết về công nghệ sử dụng

---

## CÔNG NGHỆ VÀ CÔNG CỤ DỰ KIẾN

### Backend
- **Ngôn ngữ:** Python 3.10+
- **Framework:** FastAPI / Django
- **Database:** PostgreSQL
- **ORM:** SQLAlchemy / Django ORM

### Frontend
- **Framework:** React.js / Vue.js
- **UI Library:** Material-UI / Ant Design
- **State Management:** Redux / Vuex

### AI Chatbot RAG
- **Vector Database:** ChromaDB / Pinecone / Qdrant
- **Embedding Model:** OpenAI Embeddings / sentence-transformers
- **LLM:** OpenAI GPT-4 / Google Gemini / Local LLM
- **Framework:** LangChain / LlamaIndex

### DevOps & Tools
- **Version Control:** Git, GitHub/GitLab
- **Containerization:** Docker
- **Deployment:** Vercel / Railway / AWS
- **IDE:** VS Code

---

## PHỤ LỤC

### Tài liệu tham khảo
- Tài liệu Đặc tả Yêu cầu (SRS)
- Tài liệu Phạm vi Dự án (Project Scope)
- Tài liệu Use Case
- Tài liệu Kiến trúc Hệ thống

### Liên hệ
- **Sinh viên thực hiện:** [Họ tên]
- **MSSV:** [Mã số]
- **Giảng viên hướng dẫn:** [Họ tên]
- **Email:** [Email]

---

## LƯU Ý

- Lộ trình này có thể điều chỉnh linh hoạt theo tình hình thực tế
- Ưu tiên hoàn thành các chức năng cốt lõi trước
- Kiểm thử thường xuyên trong quá trình phát triển
- Cập nhật tiến độ định kỳ

---

**KẾT THÚC TÀI LIỆU**

