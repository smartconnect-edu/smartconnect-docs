# CẤU TRÚC PHÂN RÃ CÔNG VIỆC (WBS)
## HỆ THỐNG QUẢN LÝ ĐÀO TẠO THÔNG MINH - SMARTCONNECT

### THÔNG TIN TÀI LIỆU

| Thuộc tính | Giá trị |
|------------|---------|
| **Tên dự án** | Hệ thống Quản lý Đào tạo Thông minh (SmartConnect) |
| **Phiên bản WBS** | 1.0 |
| **Ngày tạo** | 31/10/2025 |

---

## TỔNG QUAN WBS

### Mức độ phân rã
- **Level 1:** Các giai đoạn chính (Phases)
- **Level 2:** Các deliverables chính
- **Level 3:** Các công việc cụ thể (Work Packages)
- **Level 4:** Các tasks chi tiết

### Ký hiệu
- **ID:** Mã công việc (VD: 1.1.1)
- **Tên công việc:** Mô tả ngắn gọn
- **Thời lượng:** Số ngày công
- **Phụ thuộc:** Công việc tiên quyết
- **Người phụ trách:** Vai trò chịu trách nhiệm

---

## CẤU TRÚC TỔNG QUAN

```mermaid
graph TD
    A[Dự án: Hệ thống Quản lý Đào tạo] --> B[1. Khởi động]
    A --> C[2. Phân tích & Thiết kế]
    A --> D[3. Phát triển]
    A --> E[4. Kiểm thử]
    A --> F[5. Triển khai]
    A --> G[6. Hoàn thiện]
    
    B --> B1[1.1 Lập kế hoạch]
    B --> B2[1.2 Thiết lập môi trường]
    
    C --> C1[2.1 Phân tích nghiệp vụ]
    C --> C2[2.2 Thiết kế kiến trúc]
    C --> C3[2.3 Thiết kế DB]
    C --> C4[2.4 Thiết kế UI/UX]
    
    D --> D1[3.1 Backend APIs]
    D --> D2[3.2 Frontend]
    D --> D3[3.3 AI Chatbot RAG]
    D --> D4[3.4 Tích hợp]
    
    E --> E1[4.1 Unit Testing]
    E --> E2[4.2 Integration Testing]
    E --> E3[4.3 UAT]
    
    F --> F1[5.1 Deployment]
    F --> F2[5.2 Documentation]
    
    G --> G1[6.1 Báo cáo đồ án]
    G --> G2[6.2 Slides & Demo]
    
    style A fill:#e3f2fd
    style B fill:#fff3e0
    style C fill:#f3e5f5
    style D fill:#e8f5e9
    style E fill:#fff9c4
    style F fill:#fce4ec
    style G fill:#e0f2f1
```

---

## WORK BREAKDOWN STRUCTURE

### 1. KHỞI ĐỘNG DỰ ÁN (Project Initiation)

#### 1.1. Lập kế hoạch dự án
- **1.1.1** Họp khởi động dự án (Kickoff meeting)
  - Thời lượng: 1 ngày
  - Người phụ trách: Project Manager
  - Deliverable: Biên bản họp

- **1.1.2** Xác định stakeholders
  - Thời lượng: 2 ngày
  - Người phụ trách: Project Manager
  - Deliverable: Danh sách stakeholders

- **1.1.3** Viết tài liệu Phạm vi dự án (Scope)
  - Thời lượng: 3 ngày
  - Người phụ trách: Business Analyst
  - Deliverable: PROJECT_SCOPE.md

- **1.1.4** Viết tài liệu Đặc tả yêu cầu (SRS)
  - Thời lượng: 5 ngày
  - Người phụ trách: Business Analyst
  - Deliverable: SRS.md
  - Phụ thuộc: 1.1.3

- **1.1.5** Tạo WBS
  - Thời lượng: 2 ngày
  - Người phụ trách: Project Manager
  - Deliverable: WBS.md
  - Phụ thuộc: 1.1.4

- **1.1.6** Lập Roadmap và Timeline
  - Thời lượng: 2 ngày
  - Người phụ trách: Project Manager
  - Deliverable: ROADMAP.md, TIMELINE.md
  - Phụ thuộc: 1.1.5

#### 1.2. Thiết lập môi trường
- **1.2.1** Chọn công nghệ stack
  - Thời lượng: 3 ngày
  - Người phụ trách: Technical Lead
  - Deliverable: Tech stack document

- **1.2.2** Thiết lập Git repository
  - Thời lượng: 1 ngày
  - Người phụ trách: DevOps Engineer
  - Deliverable: Git repo với branching strategy

- **1.2.3** Cấu hình CI/CD pipeline
  - Thời lượng: 3 ngày
  - Người phụ trách: DevOps Engineer
  - Deliverable: CI/CD configuration
  - Phụ thuộc: 1.2.2

- **1.2.4** Thiết lập môi trường Development
  - Thời lượng: 2 ngày
  - Người phụ trách: DevOps Engineer
  - Deliverable: Dev environment

- **1.2.5** Thiết lập môi trường Staging
  - Thời lượng: 2 ngày
  - Người phụ trách: DevOps Engineer
  - Deliverable: Staging environment
  - Phụ thuộc: 1.2.4

**Tổng thời gian Phase 1:** 5 ngày công

---

### 2. PHÂN TÍCH VÀ THIẾT KẾ (Analysis & Design)

#### 2.1. Thiết kế hệ thống
- **2.1.1** Thiết kế kiến trúc tổng thể
  - Thời lượng: 5 ngày
  - Người phụ trách: Solution Architect
  - Deliverable: System Architecture Document

- **2.1.2** Thiết kế Database Schema
  - Thời lượng: 5 ngày
  - Người phụ trách: Database Architect
  - Deliverable: ERD, Database Schema
  - Phụ thuộc: 2.1.1

- **2.1.3** Thiết kế API
  - Thời lượng: 5 ngày
  - Người phụ trách: Backend Lead
  - Deliverable: API Specification (OpenAPI)
  - Phụ thuộc: 2.1.1

- **2.1.4** Thiết kế AI Chatbot Architecture
  - Thời lượng: 5 ngày
  - Người phụ trách: AI/ML Engineer
  - Deliverable: AI Architecture Document
  - Phụ thuộc: 2.1.1

#### 2.2. Thiết kế UI/UX
- **2.2.1** Nghiên cứu người dùng (User Research)
  - Thời lượng: 3 ngày
  - Người phụ trách: UX Designer
  - Deliverable: User personas, User journey maps

- **2.2.2** Wireframes
  - Thời lượng: 5 ngày
  - Người phụ trách: UX Designer
  - Deliverable: Low-fidelity wireframes
  - Phụ thuộc: 2.2.1

- **2.2.3** UI Mockups
  - Thời lượng: 7 ngày
  - Người phụ trách: UI Designer
  - Deliverable: High-fidelity mockups
  - Phụ thuộc: 2.2.2

- **2.2.4** Design System
  - Thời lượng: 5 ngày
  - Người phụ trách: UI Designer
  - Deliverable: Component library, Style guide
  - Phụ thuộc: 2.2.3

- **2.2.5** Prototype tương tác
  - Thời lượng: 3 ngày
  - Người phụ trách: UX Designer
  - Deliverable: Interactive prototype (Figma)
  - Phụ thuộc: 2.2.3

#### 2.3. Chuẩn bị dữ liệu
- **2.3.1** Thu thập dữ liệu mẫu
  - Thời lượng: 3 ngày
  - Người phụ trách: Business Analyst
  - Deliverable: Sample data

- **2.3.2** Chuẩn bị dataset cho AI
  - Thời lượng: 7 ngày
  - Người phụ trách: AI/ML Engineer
  - Deliverable: Training dataset (FAQs, documents)
  - Phụ thuộc: 2.3.1

- **2.3.3** Xây dựng knowledge base
  - Thời lượng: 5 ngày
  - Người phụ trách: Content Specialist
  - Deliverable: Knowledge base documents
  - Phụ thuộc: 2.3.2

**Tổng thời gian Phase 2:** 7 ngày công

---

### 3. PHÁT TRIỂN - PHASE 1 (MVP)

#### 3.1. Backend Development - Core
- **3.1.1** Thiết lập project structure
  - Thời lượng: 2 ngày
  - Người phụ trách: Backend Lead
  - Deliverable: Project skeleton

- **3.1.2** Xây dựng Authentication module
  - Thời lượng: 5 ngày
  - Người phụ trách: Backend Developer 1
  - Deliverable: Login, Logout, JWT auth
  - Phụ thuộc: 3.1.1

- **3.1.3** Xây dựng Authorization module (RBAC)
  - Thời lượng: 5 ngày
  - Người phụ trách: Backend Developer 1
  - Deliverable: Role-based access control
  - Phụ thuộc: 3.1.2

- **3.1.4** Xây dựng User Management module
  - Thời lượng: 5 ngày
  - Người phụ trách: Backend Developer 2
  - Deliverable: CRUD users, profiles
  - Phụ thuộc: 3.1.3

#### 3.2. Backend Development - Portal Sinh viên
- **3.2.1** API Quản lý hồ sơ sinh viên
  - Thời lượng: 5 ngày
  - Người phụ trách: Backend Developer 1
  - Deliverable: Student profile APIs
  - Phụ thuộc: 3.1.4

- **3.2.2** API Đăng ký môn học
  - Thời lượng: 7 ngày
  - Người phụ trách: Backend Developer 2
  - Deliverable: Course registration APIs
  - Phụ thuộc: 3.2.1

- **3.2.3** API Tra cứu điểm
  - Thời lượng: 5 ngày
  - Người phụ trách: Backend Developer 1
  - Deliverable: Grade APIs
  - Phụ thuộc: 3.2.1

- **3.2.4** API Lịch học, lịch thi
  - Thời lượng: 5 ngày
  - Người phụ trách: Backend Developer 2
  - Deliverable: Schedule APIs
  - Phụ thuộc: 3.2.1

- **3.2.5** API Thông báo
  - Thời lượng: 5 ngày
  - Người phụ trách: Backend Developer 1
  - Deliverable: Notification APIs
  - Phụ thuộc: 3.2.1

#### 3.3. Backend Development - Quản lý Đào tạo
- **3.3.1** API Quản lý chương trình đào tạo
  - Thời lượng: 7 ngày
  - Người phụ trách: Backend Developer 3
  - Deliverable: Program management APIs
  - Phụ thuộc: 3.1.4

- **3.3.2** API Quản lý môn học
  - Thời lượng: 7 ngày
  - Người phụ trách: Backend Developer 3
  - Deliverable: Course management APIs
  - Phụ thuộc: 3.3.1

- **3.3.3** API Quản lý lớp học
  - Thời lượng: 5 ngày
  - Người phụ trách: Backend Developer 3
  - Deliverable: Class management APIs
  - Phụ thuộc: 3.3.2

- **3.3.4** API Quản lý điểm
  - Thời lượng: 7 ngày
  - Người phụ trách: Backend Developer 2
  - Deliverable: Grade management APIs
  - Phụ thuộc: 3.3.3

- **3.3.5** API Quản lý lịch
  - Thời lượng: 5 ngày
  - Người phụ trách: Backend Developer 3
  - Deliverable: Schedule management APIs
  - Phụ thuộc: 3.3.3

#### 3.4. AI Chatbot Development
- **3.4.1** Chọn và setup AI model
  - Thời lượng: 5 ngày
  - Người phụ trách: AI/ML Engineer
  - Deliverable: Base model setup

- **3.4.2** Xây dựng NLP pipeline
  - Thời lượng: 7 ngày
  - Người phụ trách: AI/ML Engineer
  - Deliverable: Intent classification, Entity extraction
  - Phụ thuộc: 3.4.1

- **3.4.3** Fine-tune model với domain data
  - Thời lượng: 10 ngày
  - Người phụ trách: AI/ML Engineer
  - Deliverable: Fine-tuned model
  - Phụ thuộc: 3.4.2

- **3.4.4** Xây dựng Chatbot API service
  - Thời lượng: 7 ngày
  - Người phụ trách: Backend Developer 1
  - Deliverable: Chatbot REST API
  - Phụ thuộc: 3.4.3

- **3.4.5** Tích hợp document search
  - Thời lượng: 7 ngày
  - Người phụ trách: AI/ML Engineer
  - Deliverable: Document retrieval system
  - Phụ thuộc: 3.4.3

- **3.4.6** Xây dựng conversation management
  - Thời lượng: 5 ngày
  - Người phụ trách: Backend Developer 1
  - Deliverable: Context handling, History
  - Phụ thuộc: 3.4.4

#### 3.5. Frontend Development - Core
- **3.5.1** Thiết lập project structure (React/Vue)
  - Thời lượng: 2 ngày
  - Người phụ trách: Frontend Lead
  - Deliverable: Project skeleton

- **3.5.2** Xây dựng component library
  - Thời lượng: 7 ngày
  - Người phụ trách: Frontend Developer 1
  - Deliverable: Reusable components
  - Phụ thuộc: 3.5.1

- **3.5.3** Xây dựng Layout chung
  - Thời lượng: 3 ngày
  - Người phụ trách: Frontend Developer 1
  - Deliverable: Layout components
  - Phụ thuộc: 3.5.2

- **3.5.4** Trang Login/Logout
  - Thời lượng: 3 ngày
  - Người phụ trách: Frontend Developer 2
  - Deliverable: Login page
  - Phụ thuộc: 3.5.3

- **3.5.5** State management setup
  - Thời lượng: 2 ngày
  - Người phụ trách: Frontend Lead
  - Deliverable: Redux/Vuex/Pinia setup
  - Phụ thuộc: 3.5.1

#### 3.6. Frontend Development - Portal Sinh viên
- **3.6.1** Dashboard sinh viên
  - Thời lượng: 5 ngày
  - Người phụ trách: Frontend Developer 1
  - Deliverable: Dashboard page
  - Phụ thuộc: 3.5.5

- **3.6.2** Trang Hồ sơ cá nhân
  - Thời lượng: 5 ngày
  - Người phụ trách: Frontend Developer 2
  - Deliverable: Profile page
  - Phụ thuộc: 3.5.5

- **3.6.3** Trang Đăng ký môn học
  - Thời lượng: 7 ngày
  - Người phụ trách: Frontend Developer 1
  - Deliverable: Course registration page
  - Phụ thuộc: 3.6.1

- **3.6.4** Trang Tra cứu điểm
  - Thời lượng: 5 ngày
  - Người phụ trách: Frontend Developer 2
  - Deliverable: Grade page
  - Phụ thuộc: 3.6.1

- **3.6.5** Trang Lịch học, lịch thi
  - Thời lượng: 5 ngày
  - Người phụ trách: Frontend Developer 1
  - Deliverable: Schedule page
  - Phụ thuộc: 3.6.1

- **3.6.6** Trang Thông báo
  - Thời lượng: 5 ngày
  - Người phụ trách: Frontend Developer 2
  - Deliverable: Notification page
  - Phụ thuộc: 3.6.1

#### 3.7. Frontend Development - Admin Panel
- **3.7.1** Dashboard Admin
  - Thời lượng: 5 ngày
  - Người phụ trách: Frontend Developer 3
  - Deliverable: Admin dashboard
  - Phụ thuộc: 3.5.5

- **3.7.2** Trang Quản lý người dùng
  - Thời lượng: 5 ngày
  - Người phụ trách: Frontend Developer 3
  - Deliverable: User management page
  - Phụ thuộc: 3.7.1

- **3.7.3** Trang Quản lý chương trình đào tạo
  - Thời lượng: 7 ngày
  - Người phụ trách: Frontend Developer 3
  - Deliverable: Program management page
  - Phụ thuộc: 3.7.1

- **3.7.4** Trang Quản lý môn học
  - Thời lượng: 7 ngày
  - Người phụ trách: Frontend Developer 4
  - Deliverable: Course management page
  - Phụ thuộc: 3.7.1

- **3.7.5** Trang Quản lý lớp học
  - Thời lượng: 7 ngày
  - Người phụ trách: Frontend Developer 4
  - Deliverable: Class management page
  - Phụ thuộc: 3.7.4

- **3.7.6** Trang Quản lý điểm
  - Thời lượng: 7 ngày
  - Người phụ trách: Frontend Developer 3
  - Deliverable: Grade management page
  - Phụ thuộc: 3.7.1

- **3.7.7** Trang Báo cáo và thống kê
  - Thời lượng: 7 ngày
  - Người phụ trách: Frontend Developer 4
  - Deliverable: Reports page
  - Phụ thuộc: 3.7.1

#### 3.8. Frontend Development - Chatbot UI
- **3.8.1** Xây dựng Chat widget
  - Thời lượng: 5 ngày
  - Người phụ trách: Frontend Developer 2
  - Deliverable: Chat interface
  - Phụ thuộc: 3.5.5

- **3.8.2** Tích hợp Chatbot API
  - Thời lượng: 3 ngày
  - Người phụ trách: Frontend Developer 2
  - Deliverable: API integration
  - Phụ thuộc: 3.8.1

- **3.8.3** Chat history và persistence
  - Thời lượng: 3 ngày
  - Người phụ trách: Frontend Developer 2
  - Deliverable: History feature
  - Phụ thuộc: 3.8.2

**Tổng thời gian Phase 3:** 18 ngày công

---

### 4. PHÁT TRIỂN - PHASE 2 (Full Features)

#### 4.1. Tính năng nâng cao Portal
- **4.1.1** Module Đơn từ trực tuyến
  - Thời lượng: 10 ngày
  - Người phụ trách: Full-stack Developer
  - Deliverable: Online forms module

- **4.1.2** Module Quản lý văn bản
  - Thời lượng: 10 ngày
  - Người phụ trách: Full-stack Developer
  - Deliverable: Document management

- **4.1.3** Tích hợp thanh toán học phí
  - Thời lượng: 7 ngày
  - Người phụ trách: Backend Developer
  - Deliverable: Payment gateway integration

- **4.1.4** Xuất báo cáo Excel/PDF
  - Thời lượng: 5 ngày
  - Người phụ trách: Backend Developer
  - Deliverable: Report export feature

#### 4.2. Tính năng nâng cao Chatbot
- **4.2.1** Multi-turn conversation
  - Thời lượng: 7 ngày
  - Người phụ trách: AI/ML Engineer
  - Deliverable: Context-aware responses

- **4.2.2** Personalization
  - Thời lượng: 7 ngày
  - Người phụ trách: AI/ML Engineer
  - Deliverable: User-specific responses

- **4.2.3** Sentiment analysis
  - Thời lượng: 5 ngày
  - Người phụ trách: AI/ML Engineer
  - Deliverable: Emotion detection

- **4.2.4** Analytics dashboard
  - Thời lượng: 5 ngày
  - Người phụ trách: Full-stack Developer
  - Deliverable: Chatbot analytics

#### 4.3. Thông báo đa kênh
- **4.3.1** Email notifications
  - Thời lượng: 5 ngày
  - Người phụ trách: Backend Developer
  - Deliverable: Email service

- **4.3.2** Push notifications
  - Thời lượng: 7 ngày
  - Người phụ trách: Full-stack Developer
  - Deliverable: Web push notifications

- **4.3.3** SMS notifications (optional)
  - Thời lượng: 5 ngày
  - Người phụ trách: Backend Developer
  - Deliverable: SMS integration

#### 4.4. Tính năng bổ sung
- **4.4.1** SSO integration
  - Thời lượng: 7 ngày
  - Người phụ trách: Backend Developer
  - Deliverable: Google/Microsoft SSO

- **4.4.2** Advanced search
  - Thời lượng: 7 ngày
  - Người phụ trách: Backend Developer
  - Deliverable: Elasticsearch integration

- **4.4.3** Audit logging
  - Thời lượng: 5 ngày
  - Người phụ trách: Backend Developer
  - Deliverable: Comprehensive logs

**Tổng thời gian Phase 4:** 5 ngày công

---

### 5. TESTING & QA

#### 5.1. Unit Testing
- **5.1.1** Backend unit tests
  - Thời lượng: 15 ngày (song song với dev)
  - Người phụ trách: Backend Developers
  - Deliverable: Unit tests (>80% coverage)

- **5.1.2** Frontend unit tests
  - Thời lượng: 10 ngày (song song với dev)
  - Người phụ trách: Frontend Developers
  - Deliverable: Component tests

#### 5.2. Integration Testing
- **5.2.1** API integration tests
  - Thời lượng: 10 ngày
  - Người phụ trách: QA Engineer 1
  - Deliverable: Integration test suite

- **5.2.2** End-to-end tests
  - Thời lượng: 10 ngày
  - Người phụ trách: QA Engineer 2
  - Deliverable: E2E test suite (Cypress/Playwright)

#### 5.3. System Testing
- **5.3.1** Functional testing
  - Thời lượng: 15 ngày
  - Người phụ trách: QA Team
  - Deliverable: Test cases executed

- **5.3.2** Performance testing
  - Thời lượng: 7 ngày
  - Người phụ trách: QA Engineer 1
  - Deliverable: Performance test results

- **5.3.3** Security testing
  - Thời lượng: 7 ngày
  - Người phụ trách: Security Specialist
  - Deliverable: Security audit report

- **5.3.4** Usability testing
  - Thời lượng: 5 ngày
  - Người phụ trách: UX Designer
  - Deliverable: Usability test report

#### 5.4. AI Model Testing
- **5.4.1** Accuracy testing
  - Thời lượng: 7 ngày
  - Người phụ trách: AI/ML Engineer
  - Deliverable: Model evaluation report

- **5.4.2** A/B testing
  - Thời lượng: 5 ngày
  - Người phụ trách: AI/ML Engineer
  - Deliverable: Comparison results

#### 5.5. User Acceptance Testing (UAT)
- **5.5.1** Chuẩn bị UAT
  - Thời lượng: 3 ngày
  - Người phụ trách: Business Analyst
  - Deliverable: UAT plan, Test data

- **5.5.2** Thực hiện UAT
  - Thời lượng: 10 ngày
  - Người phụ trách: End Users + QA
  - Deliverable: UAT report

- **5.5.3** Fix bugs từ UAT
  - Thời lượng: 7 ngày
  - Người phụ trách: Dev Team
  - Deliverable: Bug fixes

**Tổng thời gian Phase 5:** 5 ngày công (song song)

---

### 6. DEPLOYMENT & GO-LIVE

#### 6.1. Chuẩn bị Production
- **6.1.1** Thiết lập Production environment
  - Thời lượng: 5 ngày
  - Người phụ trách: DevOps Engineer
  - Deliverable: Production servers

- **6.1.2** Cấu hình database production
  - Thời lượng: 3 ngày
  - Người phụ trách: Database Admin
  - Deliverable: Production DB

- **6.1.3** Thiết lập monitoring
  - Thời lượng: 3 ngày
  - Người phụ trách: DevOps Engineer
  - Deliverable: Monitoring tools (Prometheus, Grafana)

- **6.1.4** Thiết lập logging
  - Thời lượng: 2 ngày
  - Người phụ trách: DevOps Engineer
  - Deliverable: Log aggregation (ELK stack)

- **6.1.5** SSL/TLS certificates
  - Thời lượng: 1 ngày
  - Người phụ trách: DevOps Engineer
  - Deliverable: HTTPS setup

#### 6.2. Data Migration
- **6.2.1** Chuẩn bị data migration scripts
  - Thời lượng: 7 ngày
  - Người phụ trách: Backend Developer
  - Deliverable: Migration scripts

- **6.2.2** Test migration trên staging
  - Thời lượng: 3 ngày
  - Người phụ trách: Database Admin
  - Deliverable: Test results

- **6.2.3** Thực hiện migration
  - Thời lượng: 2 ngày
  - Người phụ trách: Database Admin
  - Deliverable: Migrated data

#### 6.3. Deployment
- **6.3.1** Build production release
  - Thời lượng: 1 ngày
  - Người phụ trách: DevOps Engineer
  - Deliverable: Release artifacts

- **6.3.2** Deploy backend services
  - Thời lượng: 2 ngày
  - Người phụ trách: DevOps Engineer
  - Deliverable: Live backend

- **6.3.3** Deploy frontend
  - Thời lượng: 1 ngày
  - Người phụ trách: DevOps Engineer
  - Deliverable: Live frontend

- **6.3.4** Deploy AI services
  - Thời lượng: 2 ngày
  - Người phụ trách: AI/ML Engineer + DevOps
  - Deliverable: Live chatbot

#### 6.4. Go-Live
- **6.4.1** Smoke testing
  - Thời lượng: 1 ngày
  - Người phụ trách: QA Team
  - Deliverable: Smoke test results

- **6.4.2** Soft launch (limited users)
  - Thời lượng: 3 ngày
  - Người phụ trách: Project Manager
  - Deliverable: Pilot results

- **6.4.3** Full launch
  - Thời lượng: 1 ngày
  - Người phụ trách: Project Manager
  - Deliverable: Official launch

- **6.4.4** Monitoring và support
  - Thời lượng: 7 ngày (intensive)
  - Người phụ trách: Entire team
  - Deliverable: Stability report

**Tổng thời gian Phase 6:** 2 ngày công

---

### 7. TÀI LIỆU VÀ ĐÀO TẠO

#### 7.1. Tài liệu kỹ thuật
- **7.1.1** API Documentation
  - Thời lượng: 5 ngày
  - Người phụ trách: Backend Lead
  - Deliverable: OpenAPI docs

- **7.1.2** Database Documentation
  - Thời lượng: 3 ngày
  - Người phụ trách: Database Admin
  - Deliverable: DB schema docs

- **7.1.3** Deployment Guide
  - Thời lượng: 3 ngày
  - Người phụ trách: DevOps Engineer
  - Deliverable: Deployment manual

- **7.1.4** Troubleshooting Guide
  - Thời lượng: 3 ngày
  - Người phụ trách: Technical Lead
  - Deliverable: Troubleshooting docs

#### 7.2. Tài liệu người dùng
- **7.2.1** Hướng dẫn sinh viên
  - Thời lượng: 5 ngày
  - Người phụ trách: Technical Writer
  - Deliverable: Student manual

- **7.2.2** Hướng dẫn giảng viên
  - Thời lượng: 5 ngày
  - Người phụ trách: Technical Writer
  - Deliverable: Teacher manual

- **7.2.3** Hướng dẫn quản trị viên
  - Thời lượng: 5 ngày
  - Người phụ trách: Technical Writer
  - Deliverable: Admin manual

- **7.2.4** Video tutorials
  - Thời lượng: 7 ngày
  - Người phụ trách: Content Creator
  - Deliverable: Tutorial videos

#### 7.3. Đào tạo
- **7.3.1** Chuẩn bị tài liệu đào tạo
  - Thời lượng: 5 ngày
  - Người phụ trách: Business Analyst
  - Deliverable: Training materials

- **7.3.2** Đào tạo quản trị viên
  - Thời lượng: 2 ngày
  - Người phụ trách: Technical Lead
  - Deliverable: Trained admins

- **7.3.3** Đào tạo nhân viên phòng đào tạo
  - Thời lượng: 3 ngày
  - Người phụ trách: Business Analyst
  - Deliverable: Trained staff

- **7.3.4** Đào tạo giảng viên (webinar)
  - Thời lượng: 2 ngày
  - Người phụ trách: Technical Writer
  - Deliverable: Trained teachers

- **7.3.5** Hướng dẫn sinh viên (online)
  - Thời lượng: 1 ngày
  - Người phụ trách: Technical Writer
  - Deliverable: Tutorial published

**Tổng thời gian Phase 7:** 3 ngày công (song song)

---

### 8. HỖ TRỢ VÀ BẢO TRÌ

#### 8.1. Hypercare period
- **8.1.1** Hỗ trợ tích cực (30 ngày đầu)
  - Thời lượng: 30 ngày
  - Người phụ trách: Support Team
  - Deliverable: Incident reports

- **8.1.2** Thu thập feedback
  - Thời lượng: 30 ngày
  - Người phụ trách: Product Owner
  - Deliverable: Feedback analysis

- **8.1.3** Bug fixes và improvements
  - Thời lượng: 30 ngày
  - Người phụ trách: Dev Team
  - Deliverable: Patches

#### 8.2. Continuous improvement
- **8.2.1** Cải thiện AI model
  - Thời lượng: Ongoing
  - Người phụ trách: AI/ML Engineer
  - Deliverable: Updated models

- **8.2.2** Performance optimization
  - Thời lượng: Ongoing
  - Người phụ trách: Dev Team
  - Deliverable: Optimizations

**Tổng thời gian Phase 8:** 7 ngày (sau đó chuyển sang maintenance)

---

## TỔNG HỢP THỜI GIAN

| Phase | Tên giai đoạn | Thời lượng (ngày) |
|-------|---------------|-------------------|
| 1 | Khởi động dự án | 5 |
| 2 | Phân tích & Thiết kế | 7 |
| 3 | Phát triển MVP | 18 |
| 4 | Full Features | 5 |
| 5 | Testing & QA | 5* |
| 6 | Deployment | 2 |
| 7 | Tài liệu & Đào tạo | 3* |
| 8 | Hypercare | 7 |

**Tổng cộng:** 45 ngày (nhiều công việc chạy song song)

---

## RESOURCE ALLOCATION

### Đội ngũ dự án

| Vai trò | Số lượng | Giai đoạn tham gia |
|---------|----------|-------------------|
| Project Manager | 1 | Toàn bộ dự án |
| Business Analyst | 1 | Phase 1-2, 7 |
| Solution Architect | 1 | Phase 2 |
| Technical Lead | 1 | Toàn bộ dự án |
| Backend Developers | 3 | Phase 3-6 |
| Frontend Developers | 4 | Phase 3-6 |
| AI/ML Engineer | 1 | Phase 2-8 |
| DevOps Engineer | 1 | Toàn bộ dự án |
| Database Admin | 1 | Phase 2, 6 |
| UI/UX Designer | 2 | Phase 2 |
| QA Engineers | 2 | Phase 5-6 |
| Technical Writer | 1 | Phase 7 |
| Security Specialist | 1 | Phase 5 |

**Tổng: 21 người** (không phải lúc nào cũng full-time)

---

## DEPENDENCIES & CRITICAL PATH

### Critical Path
1. Khởi động → Thiết kế → Backend Core → Frontend Core
2. Backend APIs → Frontend Pages
3. AI Model Training → Chatbot Integration
4. Testing → Deployment → Go-Live

### Key Dependencies
- Frontend phụ thuộc vào Backend APIs
- Chatbot UI phụ thuộc vào Chatbot API
- UAT phụ thuộc vào hoàn thành tất cả features
- Deployment phụ thuộc vào pass UAT

---

## RISKS & MITIGATION

| Rủi ro | Impact | Biện pháp |
|--------|--------|-----------|
| Chậm trễ AI training | High | Bắt đầu sớm, có fallback |
| Thiếu dữ liệu test | Medium | Chuẩn bị data sớm |
| Scope creep | High | Change control process |
| Resource unavailability | High | Buffer time, backup resources |

---

**Phê duyệt WBS**

| Vai trò | Họ tên | Chữ ký | Ngày |
|---------|--------|--------|------|
| Project Manager | | | |
| Technical Lead | | | |
| Product Owner | | | |

---

**Lịch sử thay đổi**

| Phiên bản | Ngày | Thay đổi |
|-----------|------|----------|
| 1.0 | 31/10/2025 | Phiên bản khởi tạo |

