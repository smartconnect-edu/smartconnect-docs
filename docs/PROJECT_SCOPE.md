# PHẠM VI DỰ ÁN (PROJECT SCOPE)
## HỆ THỐNG QUẢN LÝ ĐÀO TẠO THÔNG MINH - SMARTCONNECT

### 1. THÔNG TIN TỔNG QUAN DỰ ÁN

**Tên dự án:** Hệ thống Quản lý Đào tạo Thông minh (SmartConnect)

**Phiên bản:** 1.0

**Ngày:** 31/10/2025

**Đơn vị thực hiện:** [Tên đơn vị]

---

### 2. MỤC TIÊU DỰ ÁN

#### 2.1. Mục tiêu chung
Xây dựng một hệ thống quản lý đào tạo toàn diện, tích hợp công nghệ AI nhằm:
- Số hóa toàn bộ quy trình quản lý đào tạo
- Cung cấp portal sinh viên thân thiện, dễ sử dụng
- Tự động hóa các tác vụ hành chính và hỗ trợ thông tin
- Nâng cao trải nghiệm người dùng thông qua AI chatbot

#### 2.2. Mục tiêu cụ thể
- **Số hóa quy trình:** Giảm 80% thời gian xử lý công việc giấy tờ
- **Tự động hóa:** Chatbot AI xử lý 70% câu hỏi thông thường
- **Truy cập thông tin:** Sinh viên truy cập thông tin 24/7
- **Hiệu quả quản lý:** Tăng 50% hiệu quả công tác quản lý đào tạo

---

### 3. PHẠM VI DỰ ÁN

#### 3.0. Tổng quan Phạm vi

```mermaid
mindmap
  root((Hệ thống<br/>Quản lý<br/>Đào tạo))
    Portal Sinh viên
      Đăng nhập/Đăng xuất
      Dashboard
      Quản lý hồ sơ
      Xem điểm
      Xem lịch
      Đăng ký môn học
      Nộp đơn từ
    AI Chatbot
      Hỏi đáp tự động
      Tra cứu quy chế
      Hướng dẫn
      NLP
      RAG System
    Quản lý Đào tạo
      Chương trình đào tạo
      Môn học
      Lớp học
      Điểm số
      Lịch thi
      Báo cáo
    Quản trị
      Người dùng
      Phân quyền
      Cấu hình
      Nhật ký
      Backup
```

#### 3.1. Trong phạm vi (In Scope)

**3.1.1. Portal Sinh viên**
- [BAO GỒM] Đăng nhập/Đăng xuất an toàn (SSO)
- [BAO GỒM] Dashboard cá nhân hóa
- [BAO GỒM] Quản lý hồ sơ sinh viên
- [BAO GỒM] Xem thông tin cá nhân, lịch sử học tập
- [BAO GỒM] Đăng ký môn học trực tuyến
- [BAO GỒM] Tra cứu điểm số, kết quả học tập
- [BAO GỒM] Xem lịch thi, lịch học
- [BAO GỒM] Theo dõi tiến độ học tập
- [BAO GỒM] Nộp đơn từ, yêu cầu trực tuyến
- [BAO GỒM] Nhận thông báo và tin tức

**3.1.2. Module Quản lý Đào tạo**
- [BAO GỒM] Quản lý chương trình đào tạo
- [BAO GỒM] Quản lý môn học, khóa học
- [BAO GỒM] Quản lý lớp học, phân công giảng viên
- [BAO GỒM] Quản lý kế hoạch giảng dạy
- [BAO GỒM] Quản lý điểm số và đánh giá
- [BAO GỒM] Quản lý lịch thi, lịch học
- [BAO GỒM] Quản lý đăng ký môn học
- [BAO GỒM] Báo cáo và thống kê đào tạo
- [BAO GỒM] Quản lý tốt nghiệp

**3.1.3. AI Chatbot Thông minh**
- [BAO GỒM] Hỏi đáp tự động về thông tin đào tạo
- [BAO GỒM] Tra cứu văn bản, quy định, quy chế
- [BAO GỒM] Hướng dẫn quy trình đăng ký môn học
- [BAO GỒM] Thông báo lịch thi, lịch học
- [BAO GỒM] Hỗ trợ tra cứu điểm số
- [BAO GỒM] Giải đáp thắc mắc về chương trình đào tạo
- [BAO GỒM] Tích hợp xử lý ngôn ngữ tự nhiên (NLP)
- [BAO GỒM] Học từ lịch sử hội thoại
- [BAO GỒM] Hỗ trợ đa ngôn ngữ (Tiếng Việt/Tiếng Anh)

**3.1.4. Module Thông báo & Tin tức**
- [BAO GỒM] Đăng thông báo đào tạo
- [BAO GỒM] Gửi thông báo đẩy (Push notification)
- [BAO GỒM] Email tự động
- [BAO GỒM] Thông báo qua SMS (tích hợp)
- [BAO GỒM] Quản lý danh mục tin tức

**3.1.5. Module Quản lý Văn bản**
- [BAO GỒM] Lưu trữ văn bản đào tạo
- [BAO GỒM] Phân loại và gắn thẻ văn bản
- [BAO GỒM] Tìm kiếm văn bản thông minh
- [BAO GỒM] Quản lý phiên bản văn bản
- [BAO GỒM] Quyền truy cập văn bản

**3.1.6. Module Báo cáo & Phân tích**
- [BAO GỒM] Báo cáo kết quả học tập
- [BAO GỒM] Thống kê sinh viên theo khóa, ngành
- [BAO GỒM] Phân tích dữ liệu đào tạo
- [BAO GỒM] Dashboard quản trị
- [BAO GỒM] Xuất báo cáo Excel, PDF

**3.1.7. Module Quản trị Hệ thống**
- [BAO GỒM] Quản lý người dùng và phân quyền
- [BAO GỒM] Cấu hình hệ thống
- [BAO GỒM] Quản lý nhật ký hệ thống
- [BAO GỒM] Sao lưu và phục hồi dữ liệu
- [BAO GỒM] Giám sát hiệu suất hệ thống

**3.1.8. Tích hợp & API**
- [BAO GỒM] API RESTful cho tích hợp bên ngoài
- [BAO GỒM] Tích hợp với hệ thống email
- [BAO GỒM] Tích hợp cổng thanh toán (học phí)
- [BAO GỒM] Tích hợp dịch vụ SMS
- [BAO GỒM] Tích hợp Single Sign-On (SSO)

#### 3.2. Ngoài phạm vi (Out of Scope)

**Các tính năng không triển khai trong phiên bản 1.0:**
- [KHÔNG BAO GỒM] Quản lý tài chính và học phí chi tiết
- [KHÔNG BAO GỒM] Hệ thống thư viện số
- [KHÔNG BAO GỒM] E-learning và học trực tuyến
- [KHÔNG BAO GỒM] Quản lý ký túc xá
- [KHÔNG BAO GỒM] Quản lý nghiên cứu khoa học
- [KHÔNG BAO GỒM] Mạng xã hội sinh viên
- [KHÔNG BAO GỒM] Ứng dụng mobile native (iOS/Android)
- [KHÔNG BAO GỒM] Hệ thống chấm công giảng viên
- [KHÔNG BAO GỒM] Quản lý tài sản và thiết bị

*Lưu ý: Các tính năng trên có thể được xem xét trong các phiên bản tiếp theo.*

---

### 4. STAKEHOLDERS (BÊN LIÊN QUAN)

#### 4.1. Người dùng chính
- **Sinh viên:** Sử dụng portal để tra cứu thông tin, đăng ký môn học
- **Giảng viên:** Quản lý lớp học, nhập điểm, xem danh sách lớp
- **Phòng Đào tạo:** Quản lý toàn bộ quy trình đào tạo
- **Lãnh đạo:** Xem báo cáo, thống kê tổng quan

#### 4.2. Bên liên quan khác
- **Phòng IT:** Triển khai và bảo trì hệ thống
- **Phòng Tài chính:** Tích hợp thanh toán học phí
- **Phòng Hành chính:** Quản lý văn bản, thông báo

---

### 5. DELIVERABLES (SẢN PHẨM BÀN GIAO)

#### 5.1. Tài liệu
- [BAO GỒM] Tài liệu Phạm vi dự án (Project Scope)
- [BAO GỒM] Tài liệu Đặc tả Yêu cầu (SRS)
- [BAO GỒM] Tài liệu Cấu trúc Phân rã Công việc (WBS)
- [BAO GỒM] Lộ trình phát triển (Roadmap)
- [BAO GỒM] Kế hoạch tiến độ (Timeline)
- [BAO GỒM] Tài liệu thiết kế hệ thống
- [BAO GỒM] Tài liệu API Documentation
- [BAO GỒM] Hướng dẫn sử dụng cho người dùng cuối
- [BAO GỒM] Hướng dẫn quản trị hệ thống
- [BAO GỒM] Tài liệu đào tạo

#### 5.2. Sản phẩm phần mềm
- [BAO GỒM] Ứng dụng Web Portal đầy đủ chức năng
- [BAO GỒM] AI Chatbot tích hợp
- [BAO GỒM] Mobile-responsive web interface
- [BAO GỒM] Admin Dashboard
- [BAO GỒM] API Services
- [BAO GỒM] Database Schema

#### 5.3. Hạ tầng & Triển khai
- [BAO GỒM] Server production environment
- [BAO GỒM] Database production
- [BAO GỒM] Backup system
- [BAO GỒM] Monitoring tools

---

### 6. GIỚI HẠN VÀ RÀO CẢN

#### 6.1. Giới hạn kỹ thuật
- Hỗ trợ tối đa 10,000 người dùng đồng thời
- Dung lượng lưu trữ ban đầu: 1TB
- Thời gian phản hồi API: < 2 giây
- Uptime: 99.5%

#### 6.2. Giới hạn thời gian

**Thời gian thực hiện:** 12 tuần (3 tháng)

```mermaid
gantt
    title Lịch trình Dự án
    dateFormat YYYY-MM-DD
    
    section Giai đoạn 1
    Phân tích yêu cầu        :done, a1, 2025-11-03, 2w
    Thiết kế hệ thống        :active, a2, 2025-11-17, 2w
    
    section Giai đoạn 2
    Phát triển Backend       :b1, 2025-12-01, 2w
    Phát triển Frontend      :b2, 2025-12-01, 2w
    AI Chatbot RAG           :b3, 2025-12-15, 2w
    
    section Giai đoạn 3
    Kiểm thử                 :c1, 2026-01-01, 2w
    Triển khai               :c2, 2026-01-15, 1w
    Hoàn thiện báo cáo       :c3, 2026-01-22, 1w
```

**Chi tiết:**
- Giai đoạn 1 (Phân tích & Thiết kế): Tuần 1-4
- Giai đoạn 2 (Phát triển): Tuần 5-8
- Giai đoạn 3 (Kiểm thử & Triển khai): Tuần 9-12

#### 6.3. Giới hạn ngân sách
- Ngân sách phát triển: [Số tiền]
- Ngân sách hạ tầng: [Số tiền]
- Ngân sách vận hành năm đầu: [Số tiền]

---

### 7. RỦI RO VÀ GIẢ ĐỊNH

#### 7.1. Rủi ro dự án
| Rủi ro | Mức độ | Biện pháp giảm thiểu |
|--------|--------|----------------------|
| Thiếu dữ liệu đào tạo cho AI | Cao | Chuẩn bị dataset sớm, sử dụng pre-trained models |
| Chậm trễ tích hợp hệ thống cũ | Trung bình | Xác định API sớm, có kế hoạch dự phòng |
| Thay đổi yêu cầu giữa chừng | Trung bình | Quy trình quản lý thay đổi chặt chẽ |
| Vấn đề bảo mật dữ liệu | Cao | Áp dụng best practices, penetration testing |

#### 7.2. Giả định
- Có đầy đủ dữ liệu sinh viên và đào tạo hiện tại
- Hạ tầng server sẵn sàng hoặc có ngân sách cloud
- Đội ngũ phát triển có đủ kỹ năng
- Người dùng có thiết bị và kết nối internet

---

### 8. TIÊU CHÍ CHẤP NHẬN (ACCEPTANCE CRITERIA)

#### 8.1. Tiêu chí chức năng
- [BAO GỒM] Tất cả chức năng trong phạm vi hoạt động đúng
- [BAO GỒM] AI Chatbot trả lời đúng ≥ 85% câu hỏi thông thường
- [BAO GỒM] Không có lỗi nghiêm trọng (Critical bugs)
- [BAO GỒM] Pass 100% test cases

#### 8.2. Tiêu chí phi chức năng
- [BAO GỒM] Thời gian tải trang < 3 giây
- [BAO GỒM] Hỗ trợ 1000 người dùng đồng thời
- [BAO GỒM] Mobile responsive trên các thiết bị
- [BAO GỒM] Bảo mật đạt chuẩn OWASP Top 10

#### 8.3. Tiêu chí đào tạo
- [BAO GỒM] Đào tạo thành công 100% quản trị viên
- [BAO GỒM] Đào tạo 80% giảng viên và nhân viên
- [BAO GỒM] Có tài liệu hướng dẫn đầy đủ

---

### 9. PHÊ DUYỆT

#### 9.1. Chữ ký phê duyệt

| Vai trò | Họ tên | Chữ ký | Ngày |
|---------|--------|--------|------|
| Project Sponsor | | | |
| Project Manager | | | |
| Technical Lead | | | |
| Product Owner | | | |

---

### 10. LỊCH SỬ THAY ĐỔI

| Phiên bản | Ngày | Người thay đổi | Mô tả thay đổi |
|-----------|------|----------------|----------------|
| 1.0 | 31/10/2025 | [Tên] | Phiên bản khởi tạo |

---

**Ghi chú:** Tài liệu này là cơ sở cho việc triển khai dự án. Mọi thay đổi phạm vi phải được phê duyệt bằng văn bản.

