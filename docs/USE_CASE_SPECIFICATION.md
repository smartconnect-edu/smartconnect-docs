# ĐẶC TẢ USE CASE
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

1. [Tổng quan](#1-tổng-quan)
2. [Sơ đồ Use Case tổng thể](#2-sơ-đồ-use-case-tổng-thể)
3. [Định nghĩa Actor](#3-định-nghĩa-actor)
4. [Đặc tả Use Case chi tiết](#4-đặc-tả-use-case-chi-tiết)
5. [Ma trận truy xuất](#5-ma-trận-truy-xuất)

---

## 1. TỔNG QUAN

### 1.1. Mục đích
Tài liệu này mô tả chi tiết các Use Case của hệ thống SmartConnect, bao gồm:
- Các actor tham gia
- Luồng xử lý chính và phụ
- Điều kiện tiên quyết và sau khi thực hiện
- Các trường hợp ngoại lệ

### 1.2. Phạm vi
Tài liệu này bao gồm tất cả các Use Case của hệ thống SmartConnect:
- **Module Portal Sinh viên:** 15 Use Case chính
- **Module Quản lý Đào tạo:** 12 Use Case chính  
- **Module AI Chatbot:** 6 Use Case chính
- **Module Quản lý Văn bản:** 8 Use Case chính
- **Module Báo cáo:** 10 Use Case chính

---

## 2. SƠ ĐỒ USE CASE TỔNG THỂ

### 2.1. Portal Sinh viên

```
┌─────────────────────────────────────────────────────────┐
│                    PORTAL SINH VIÊN                     │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  [UC-001] Đăng nhập hệ thống            ●────────────   │
│  [UC-002] Quản lý thông tin cá nhân     ●────────────   │
│  [UC-003] Đăng ký môn học               ●────────────   │
│  [UC-004] Xem điểm số                   ●────────────   │
│  [UC-005] Xem lịch học                  ●────────────   │──────● Sinh viên
│  [UC-006] Nộp đơn từ                    ●────────────   │
│  [UC-007] Tìm kiếm thông tin            ●────────────   │
│  [UC-008] Nhận thông báo                ●────────────   │
│  [UC-009] Thanh toán học phí            ●────────────   │
│  [UC-010] Chat với hỗ trợ               ●────────────   │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 2.2. Module Quản lý Đào tạo

```
┌─────────────────────────────────────────────────────────┐
│                  QUẢN LÝ ĐÀO TẠO                        │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  [UC-011] Quản lý sinh viên             ●────────────   │
│  [UC-012] Quản lý môn học               ●────────────   │──────● Nhân viên Đào tạo
│  [UC-013] Quản lý lịch học              ●────────────   │
│  [UC-014] Quản lý điểm số               ●────────────   │
│  [UC-015] Xử lý đơn từ                  ●────────────   │
│                                                         │
│  [UC-016] Nhập điểm                     ●────────────   │──────● Giảng viên
│  [UC-017] Quản lý lớp học               ●────────────   │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 3. ĐỊNH NGHĨA ACTOR

### 3.1. Primary Actors

| Actor | Mô tả | Trách nhiệm |
|-------|--------|-------------|
| **Sinh viên** | Người dùng chính của hệ thống | - Quản lý thông tin cá nhân<br>- Đăng ký môn học<br>- Xem điểm, lịch học<br>- Nộp đơn từ |
| **Giảng viên** | Người dạy và chấm điểm | - Nhập điểm cho sinh viên<br>- Quản lý lớp học<br>- Xem thông tin sinh viên |
| **Nhân viên Đào tạo** | Quản lý quy trình đào tạo | - Quản lý sinh viên, môn học<br>- Xử lý đơn từ<br>- Lập báo cáo |
| **Quản trị viên** | Quản lý toàn bộ hệ thống | - Quản lý người dùng<br>- Cấu hình hệ thống<br>- Backup dữ liệu |
| **Lãnh đạo** | Ra quyết định dựa trên báo cáo | - Xem báo cáo tổng hợp<br>- Phê duyệt quyết định quan trọng |

### 3.2. Secondary Actors

| Actor | Mô tả | Vai trò |
|-------|--------|---------|
| **Email System** | Hệ thống gửi email | Gửi thông báo, xác thực |
| **SMS Gateway** | Cổng gửi tin nhắn | Gửi OTP, thông báo khẩn |
| **Payment Gateway** | Cổng thanh toán | Xử lý thanh toán học phí |
| **External Authentication** | Hệ thống xác thực bên ngoài | SSO (Google, Microsoft) |

---

## 4. ĐẶC TẢ USE CASE CHI TIẾT

### UC-001: Đăng nhập Hệ thống

**Mô tả:** Sinh viên đăng nhập vào hệ thống để truy cập các chức năng

| Thuộc tính | Giá trị |
|------------|---------|
| **Use Case ID** | UC-001 |
| **Tên Use Case** | Đăng nhập Hệ thống |
| **Primary Actor** | Sinh viên |
| **Stakeholders** | Sinh viên, Quản trị viên |
| **Mức độ ưu tiên** | Cao |
| **Tần suất sử dụng** | Hàng ngày |

**Điều kiện tiên quyết:**
- Sinh viên có tài khoản hợp lệ
- Hệ thống đang hoạt động
- Sinh viên truy cập trang đăng nhập

**Điều kiện sau khi thực hiện:**
- Sinh viên được xác thực thành công
- Session được tạo
- Dashboard sinh viên được hiển thị

#### Luồng xử lý chính:

1. Sinh viên truy cập trang đăng nhập
2. Sinh viên nhập mã sinh viên và mật khẩu
3. Sinh viên nhấn nút **"Đăng nhập"**
4. Hệ thống xác thực thông tin đăng nhập
5. Hệ thống tạo session cho sinh viên
6. Hệ thống ghi log đăng nhập
7. Hệ thống chuyển hướng đến Dashboard sinh viên

#### Luồng xử lý phụ:

**A1: Đăng nhập SSO**
- 2a. Sinh viên chọn đăng nhập bằng Google/Microsoft
- 3a. Hệ thống chuyển hướng đến trang xác thực
- 4a. Sinh viên xác thực tại provider
- 5a. Hệ thống nhận token và tạo session
- 6a. Tiếp tục từ bước 6

**A2: Nhớ đăng nhập**
- 2b. Sinh viên tick **"Nhớ đăng nhập"**
- 5b. Hệ thống tạo remember token
- 6b. Hệ thống lưu cookie dài hạn

#### Luồng ngoại lệ:

**E1: Thông tin đăng nhập không chính xác**
- 4.E1: Hệ thống phát hiện thông tin sai
- 4.E2: Hệ thống tăng số lần đăng nhập sai
- 4.E3: Hệ thống hiển thị thông báo lỗi
- 4.E4: Quay về bước 2

**E2: Tài khoản bị khóa**
- 4.E5: Hệ thống phát hiện tài khoản bị khóa (>5 lần sai)
- 4.E6: Hệ thống hiển thị thông báo tài khoản bị khóa
- 4.E7: Hệ thống đề xuất reset mật khẩu
- Use case kết thúc

**E3: Lỗi hệ thống**
- 4.E8: Hệ thống xảy ra lỗi kỹ thuật
- 4.E9: Hệ thống hiển thị thông báo lỗi chung
- 4.E10: Hệ thống ghi log lỗi
- Use case kết thúc

---

### UC-002: Quản lý Thông tin Cá nhân

**Mô tả:** Sinh viên xem và cập nhật thông tin cá nhân

| Thuộc tính | Giá trị |
|------------|---------|
| **Use Case ID** | UC-002 |
| **Tên Use Case** | Quản lý Thông tin Cá nhân |
| **Primary Actor** | Sinh viên |
| **Stakeholders** | Sinh viên, Nhân viên Đào tạo |
| **Mức độ ưu tiên** | Cao |
| **Tần suất sử dụng** | Hàng tuần |

**Điều kiện tiên quyết:**
- Sinh viên đã đăng nhập thành công
- Sinh viên có quyền truy cập thông tin cá nhân

**Điều kiện sau khi thực hiện:**
- Thông tin sinh viên được cập nhật (nếu có thay đổi)
- Lịch sử thay đổi được ghi lại

#### Luồng xử lý chính:

1. Sinh viên truy cập menu **"Thông tin cá nhân"**
2. Hệ thống hiển thị thông tin chi tiết:
   - Họ tên, mã sinh viên (chỉ đọc)
   - Ngày sinh, giới tính (chỉ đọc)
   - Email, số điện thoại (có thể chỉnh sửa)
   - Địa chỉ (có thể chỉnh sửa)
   - Ảnh đại diện (có thể thay đổi)
   - Khóa học, ngành học (chỉ đọc)
3. Sinh viên chỉnh sửa thông tin được phép
4. Sinh viên nhấn **"Lưu thay đổi"**
5. Hệ thống validate dữ liệu đầu vào
6. Hệ thống cập nhật thông tin
7. Hệ thống gửi email xác nhận thay đổi
8. Hệ thống hiển thị thông báo thành công

#### Luồng xử lý phụ:

**A1: Thay đổi mật khẩu**
- 3a. Sinh viên chọn **"Đổi mật khẩu"**
- 4a. Hệ thống hiển thị form đổi mật khẩu
- 5a. Sinh viên nhập mật khẩu cũ và mật khẩu mới
- 6a. Hệ thống validate mật khẩu
- 7a. Hệ thống cập nhật mật khẩu
- 8a. Hệ thống gửi email thông báo

**A2: Upload ảnh đại diện**
- 3b. Sinh viên chọn **"Thay đổi ảnh"**
- 4b. Sinh viên chọn file ảnh từ máy tính
- 5b. Hệ thống hiển thị công cụ crop ảnh
- 6b. Sinh viên chỉnh sửa và xác nhận
- 7b. Hệ thống upload và lưu ảnh

#### Luồng ngoại lệ:

**E1: Dữ liệu không hợp lệ**
- 5.E1: Hệ thống phát hiện dữ liệu không đúng định dạng
- 5.E2: Hệ thống hiển thị thông báo lỗi cụ thể
- 5.E3: Quay về bước 3

**E2: Email/SĐT đã tồn tại**
- 5.E4: Hệ thống phát hiện email/SĐT đã được sử dụng
- 5.E5: Hệ thống hiển thị thông báo trùng lặp
- 5.E6: Quay về bước 3

---

### UC-003: Đăng ký Môn học

**Mô tả:** Sinh viên đăng ký các môn học trong học kỳ

| Thuộc tính | Giá trị |
|------------|---------|
| **Use Case ID** | UC-003 |
| **Tên Use Case** | Đăng ký Môn học |
| **Primary Actor** | Sinh viên |
| **Stakeholders** | Sinh viên, Nhân viên Đào tạo, Giảng viên |
| **Mức độ ưu tiên** | Cao |
| **Tần suất sử dụng** | Theo học kỳ |

**Điều kiện tiên quyết:**
- Sinh viên đã đăng nhập
- Đang trong thời gian đăng ký môn học
- Sinh viên đã hoàn thành các môn tiên quyết

**Điều kiện sau khi thực hiện:**
- Danh sách môn học đã đăng ký được cập nhật
- Lịch học được cập nhật
- Thông báo được gửi cho giảng viên

#### Luồng xử lý chính:

1. Sinh viên truy cập **"Đăng ký môn học"**
2. Hệ thống hiển thị danh sách môn học có thể đăng ký:
   - Mã môn, tên môn học
   - Số tín chỉ
   - Giảng viên
   - Thời gian, địa điểm
   - Số lượng còn nhận
   - Trạng thái đăng ký
3. Sinh viên sử dụng bộ lọc (theo khoa, loại môn, giảng viên)
4. Sinh viên chọn môn học muốn đăng ký
5. Hệ thống kiểm tra điều kiện:
   - Môn tiên quyết đã hoàn thành
   - Không trùng lịch học
   - Còn slot đăng ký
   - Không vượt quá số tín chỉ tối đa
6. Hệ thống thêm môn học vào giỏ đăng ký
7. Sinh viên xác nhận đăng ký
8. Hệ thống lưu thông tin đăng ký
9. Hệ thống cập nhật số lượng môn học
10. Hệ thống gửi email xác nhận

#### Luồng xử lý phụ:

**A1: Xem chi tiết môn học**
- 4a. Sinh viên chọn **"Xem chi tiết"**
- 5a. Hệ thống hiển thị popup với thông tin:
  - Mô tả môn học
  - Điều kiện tiên quyết
  - Phương pháp đánh giá
  - Tài liệu tham khảo

**A2: Hủy đăng ký**
- 1b. Sinh viên truy cập **"Môn học đã đăng ký"**
- 2b. Hệ thống hiển thị danh sách đã đăng ký
- 3b. Sinh viên chọn môn muốn hủy
- 4b. Hệ thống kiểm tra thời gian cho phép hủy
- 5b. Sinh viên xác nhận hủy đăng ký
- 6b. Hệ thống cập nhật dữ liệu

#### Luồng ngoại lệ:

**E1: Không đủ điều kiện đăng ký**
- 5.E1: Hệ thống phát hiện sinh viên chưa hoàn thành môn tiên quyết
- 5.E2: Hệ thống hiển thị thông báo điều kiện thiếu
- 5.E3: Hệ thống gợi ý môn học thay thế
- Use case quay về bước 4

**E2: Trùng lịch học**
- 5.E4: Hệ thống phát hiện trùng lịch với môn đã đăng ký
- 5.E5: Hệ thống hiển thị lịch trùng lặp
- 5.E6: Hệ thống gợi ý lớp khác cùng môn
- Use case quay về bước 4

**E3: Hết slot đăng ký**
- 5.E7: Hệ thống phát hiện môn học đã đầy
- 5.E8: Hệ thống đề xuất vào danh sách chờ
- 5.E9: Sinh viên có thể đăng ký chờ

---

### UC-004: Xem Điểm số

**Mô tả:** Sinh viên xem điểm số các môn học đã hoàn thành

| Thuộc tính | Giá trị |
|------------|---------|
| **Use Case ID** | UC-004 |
| **Tên Use Case** | Xem Điểm số |
| **Primary Actor** | Sinh viên |
| **Stakeholders** | Sinh viên, Giảng viên, Nhân viên Đào tạo |
| **Mức độ ưu tiên** | Cao |
| **Tần suất sử dụng** | Hàng tuần |

**Điều kiện tiên quyết:**
- Sinh viên đã đăng nhập
- Có dữ liệu điểm trong hệ thống

**Điều kiện sau khi thực hiện:**
- Sinh viên xem được điểm số chi tiết
- Lịch sử truy cập được ghi lại

#### Luồng xử lý chính:

1. Sinh viên truy cập **"Xem điểm"**
2. Hệ thống hiển thị tùy chọn xem điểm:
   - Điểm theo học kỳ
   - Điểm tích lũy
   - Bảng điểm tổng hợp
3. Sinh viên chọn loại xem điểm
4. Hệ thống hiển thị thông tin điểm:
   - Mã môn, tên môn học
   - Điểm thành phần (Chuyên cần, Giữa kỳ, Cuối kỳ)
   - Điểm tổng kết (số và chữ)
   - Số tín chỉ, GPA môn
5. Hệ thống tính toán và hiển thị:
   - GPA học kỳ
   - GPA tích lũy
   - Xếp loại học lực
   - Tổng tín chỉ đã tích lũy

#### Luồng xử lý phụ:

**A1: Xuất bảng điểm**
- 5a. Sinh viên chọn **"Xuất PDF"**
- 6a. Hệ thống tạo file PDF bảng điểm
- 7a. Hệ thống cho phép tải xuống
- 8a. Hệ thống ghi log xuất báo cáo

**A2: Xem chi tiết điểm môn học**
- 4b. Sinh viên chọn một môn học cụ thể
- 5b. Hệ thống hiển thị popup chi tiết:
  - Phân bố điểm thành phần
  - Ngày nhập điểm
  - Giảng viên chấm
  - Ghi chú (nếu có)

**A3: Lọc điểm theo tiêu chí**
- 2c. Sinh viên chọn bộ lọc:
  - Theo học kỳ/năm học
  - Theo loại môn (bắt buộc/tự chọn)
  - Theo kết quả (đạt/không đạt)
- 3c. Hệ thống cập nhật hiển thị theo bộ lọc

#### Luồng ngoại lệ:

**E1: Chưa có điểm**
- 4.E1: Sinh viên chưa có điểm nào trong hệ thống
- 4.E2: Hệ thống hiển thị thông báo chưa có dữ liệu
- 4.E3: Hệ thống gợi ý liên hệ phòng Đào tạo

**E2: Điểm chưa được công bố**
- 4.E4: Một số môn học chưa có điểm cuối kỳ
- 4.E5: Hệ thống hiển thị trạng thái **"Chưa công bố"**
- 4.E6: Hệ thống hiển thị ngày dự kiến công bố

---

### UC-005: Xem Lịch học

**Mô tả:** Sinh viên xem lịch học các môn đã đăng ký

| Thuộc tính | Giá trị |
|------------|---------|
| **Use Case ID** | UC-005 |
| **Tên Use Case** | Xem Lịch học |
| **Primary Actor** | Sinh viên |
| **Stakeholders** | Sinh viên, Giảng viên |
| **Mức độ ưu tiên** | Cao |
| **Tần suất sử dụng** | Hàng ngày |

**Điều kiện tiên quyết:**
- Sinh viên đã đăng nhập
- Sinh viên đã đăng ký ít nhất 1 môn học

**Điều kiện sau khi thực hiện:**
- Lịch học được hiển thị đầy đủ và chính xác

#### Luồng xử lý chính:

1. Sinh viên truy cập **"Lịch học"**
2. Hệ thống hiển thị tùy chọn xem lịch:
   - Lịch theo ngày
   - Lịch theo tuần  
   - Lịch theo tháng
3. Sinh viên chọn kiểu hiển thị
4. Hệ thống hiển thị lịch học với thông tin:
   - Tên môn học, mã môn
   - Thời gian (giờ bắt đầu - kết thúc)
   - Địa điểm (phòng học, tòa nhà)
   - Giảng viên
   - Loại tiết (lý thuyết/thực hành)
   - Ghi chú đặc biệt
5. Sinh viên có thể điều hướng giữa các khoảng thời gian

#### Luồng xử lý phụ:

**A1: Xem lịch thi**
- 2a. Sinh viên chuyển tab sang **"Lịch thi"**
- 3a. Hệ thống hiển thị lịch thi với thông tin:
  - Tên môn thi
  - Ngày, giờ thi
  - Phòng thi
  - Hình thức thi (viết/viva/thực hành)
  - Thời gian làm bài
  - Ghi chú quan trọng

**A2: Export lịch**
- 4b. Sinh viên chọn **"Xuất lịch"**
- 5b. Hệ thống hiển thị tùy chọn:
  - Xuất file iCal (import vào calendar)
  - Xuất PDF
  - Xuất Excel
- 6b. Hệ thống tạo file theo định dạng chọn

**A3: Thiết lập nhắc nhở**
- 4c. Sinh viên chọn một tiết học
- 5c. Sinh viên chọn **"Thiết lập nhắc nhở"**
- 6c. Sinh viên cấu hình thời gian nhắc trước (15p, 30p, 1h)
- 7c. Hệ thống lưu cài đặt nhắc nhở

#### Luồng ngoại lệ:

**E1: Không có lịch học**
- 4.E1: Sinh viên chưa đăng ký môn học nào
- 4.E2: Hệ thống hiển thị thông báo chưa có lịch
- 4.E3: Hệ thống gợi ý đăng ký môn học

**E2: Lịch học bị thay đổi**
- 4.E4: Có thay đổi lịch học từ phòng Đào tạo
- 4.E5: Hệ thống hiển thị thông báo thay đổi
- 4.E6: Hệ thống highlight các tiết bị thay đổi

---

## 5. MA TRẬN TRUY XUẤT

### 5.1. Ma trận Use Case - Requirement

| Use Case ID | Requirement ID | Mô tả liên kết |
|-------------|----------------|----------------|
| UC-001 | FR-01.1, FR-01.2, FR-01.3, FR-01.4 | Các chức năng xác thực |
| UC-002 | FR-03.1, FR-03.2, FR-03.3, FR-03.4 | Quản lý thông tin cá nhân |
| UC-003 | FR-04.1, FR-04.2, FR-04.3, FR-04.4 | Đăng ký môn học |
| UC-004 | FR-05.1, FR-05.2, FR-05.3, FR-05.4 | Xem điểm số |
| UC-005 | FR-06.1, FR-06.2, FR-06.3 | Xem lịch học và thi |

### 5.2. Ma trận Use Case - Actor

| Use Case | Sinh viên | Giảng viên | Nhân viên ĐT | Quản trị viên | Lãnh đạo |
|----------|-----------|------------|-------------|---------------|----------|
| UC-001 | ● | ● | ● | ● | ● |
| UC-002 | ● | | | ● | |
| UC-003 | ● | | ● | ● | |
| UC-004 | ● | ● | ● | | |
| UC-005 | ● | ● | | | |

**Chú thích:**
- ● = Primary Actor (tương tác trực tiếp)
- ○ = Secondary Actor (hỗ trợ/nhận thông báo)

### 5.3. Ma trận Use Case - Độ ưu tiên

| Use Case | Mức độ ưu tiên | Sprint | Lý do |
|----------|----------------|---------|-------|
| UC-001 | Cao | 1 | Chức năng cơ bản - bắt buộc |
| UC-002 | Cao | 1 | Thông tin sinh viên cần thiết |
| UC-003 | Cao | 2 | Quy trình đăng ký quan trọng |
| UC-004 | Cao | 2 | Xem điểm là nhu cầu chính |
| UC-005 | Cao | 2 | Lịch học cần thiết hàng ngày |

---

**PHIÊN BẢN**

| Phiên bản | Ngày | Người thay đổi | Mô tả |
|-----------|------|----------------|--------|
| 1.0 | 31/10/2025 | System Analyst | Tạo tài liệu ban đầu |

---

**PHÊ DUYỆT**

| Vai trò | Họ tên | Chữ ký | Ngày |
|---------|--------|--------|------|
| Business Analyst | | | |
| System Architect | | | |
| Project Manager | | | |
