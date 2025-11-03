# ĐẶC TẢ YÊU CẦU PHẦN MÊM (SRS)
## HỆ THỐNG QUẢN LÝ ĐÀO TẠO

---

## 1. THÔNG TIN TỔNG QUAN

### 1.1. Thông tin đề tài
- **Tên đề tài:** Hệ thống Quản lý Đào tạo tích hợp AI Chatbot RAG
- **Lĩnh vực:** Hệ thống thông tin quản lý giáo dục
- **Đối tượng sử dụng:** Sinh viên, Giảng viên, Nhân viên phòng Đào tạo
- **Phạm vi triển khai:** Trường đại học, cao đẳng

### 1.2. Mục đích xây dựng
Xây dựng hệ thống web để quản lý các hoạt động đào tạo, tích hợp chatbot AI để trả lời câu hỏi của người dùng.

### 1.3. Lợi ích mang lại
- **Cho sinh viên:** Tra cứu thông tin, đăng ký môn học
- **Cho giảng viên:** Quản lý lớp học và nhập điểm
- **Cho nhân viên đào tạo:** Xử lý công việc hành chính
- **Cho nhà trường:** Quản lý dữ liệu, báo cáo thống kê

---

## 2. CHỨC NĂNG HỆ THỐNG

### 2.1. Module Portal Sinh viên

#### Chức năng đăng nhập và quản lý tài khoản
- Sinh viên đăng nhập bằng mã sinh viên và mật khẩu
- Sinh viên xem và chỉnh sửa thông tin cá nhân (email, số điện thoại, địa chỉ)
- Sinh viên thay đổi mật khẩu
- Sinh viên upload ảnh đại diện

#### Chức năng đăng ký môn học
- Sinh viên xem danh sách môn học có thể đăng ký trong học kỳ
- Sinh viên lọc môn học theo khoa, loại môn, giảng viên
- Sinh viên xem chi tiết môn học (mô tả, điều kiện tiên quyết, lịch học)
- Sinh viên chọn và đăng ký môn học
- Sinh viên xem danh sách môn học đã đăng ký
- Sinh viên hủy đăng ký môn học (trong thời gian cho phép)

#### Chức năng xem điểm số
- Sinh viên xem điểm số theo từng học kỳ
- Sinh viên xem điểm tích lũy tổng hợp
- Sinh viên xem chi tiết điểm từng môn (điểm thành phần, điểm tổng kết)
- Sinh viên xem GPA học kỳ và GPA tích lũy
- Sinh viên xuất bảng điểm dưới dạng PDF

#### Chức năng xem lịch học và lịch thi
- Sinh viên xem lịch học theo ngày, tuần, tháng
- Sinh viên xem thông tin chi tiết từng tiết học (môn, giảng viên, phòng học)
- Sinh viên xem lịch thi các môn đã đăng ký
- Sinh viên xuất lịch học dưới dạng PDF hoặc file iCal



### 2.2. Module AI Chatbot

#### Chức năng hỏi đáp
- Sinh viên đặt câu hỏi bằng tiếng Việt hoặc tiếng Anh
- Chatbot trả lời các câu hỏi về thông báo và thông tin từ phòng Đào tạo:
  - Thông báo lịch đăng ký môn học
  - Thông báo lịch thi, lịch học
  - Quy chế đào tạo và văn bản hướng dẫn
  - Thông báo thay đổi chương trình đào tạo
  - Hướng dẫn các quy trình hành chính
- Chatbot cung cấp thông tin chính thức từ phòng Đào tạo
- Chatbot lưu lịch sử hội thoại

### 2.3. Module Quản lý Đào tạo (Dành cho nhân viên)

#### Chức năng quản lý sinh viên
- Nhân viên thêm, sửa, xóa thông tin sinh viên
- Nhân viên xem danh sách sinh viên theo khóa, ngành
- Nhân viên tìm kiếm sinh viên theo mã, tên, lớp

#### Chức năng quản lý môn học
- Nhân viên tạo môn học mới
- Nhân viên phân công giảng viên cho môn học
- Nhân viên thiết lập lịch học cho từng môn
- Nhân viên quản lý danh sách sinh viên đăng ký môn học

#### Chức năng xử lý đơn từ
- Nhân viên xem danh sách đơn từ chờ xử lý
- Nhân viên phê duyệt hoặc từ chối đơn từ
- Nhân viên gửi thông báo kết quả xử lý cho sinh viên

### 2.4. Module Giảng viên

#### Chức năng quản lý lớp học
- Giảng viên xem danh sách lớp học được phân công
- Giảng viên xem danh sách sinh viên trong từng lớp
- Giảng viên điểm danh sinh viên

#### Chức năng nhập điểm
- Giảng viên nhập điểm thành phần (chuyên cần, giữa kỳ, cuối kỳ)
- Giảng viên tính điểm tổng kết theo công thức
- Giảng viên xuất danh sách điểm lớp

---

## 3. NGƯỜI DÙNG VÀ QUYỀN HẠN

### 3.1. Sinh viên
**Có thể làm:**
- Đăng nhập vào hệ thống
- Xem và chỉnh sửa thông tin cá nhân
- Đăng ký và hủy đăng ký môn học
- Xem điểm số và lịch học
- Nộp đơn từ trực tuyến
- Chat với AI chatbot

**Không thể làm:**
- Xem thông tin sinh viên khác
- Chỉnh sửa điểm số
- Truy cập chức năng quản lý

### 3.2. Giảng viên
**Có thể làm:**
- Xem danh sách lớp học được phân công
- Nhập và chỉnh sửa điểm số sinh viên
- Xem thông tin sinh viên trong lớp
- Xuất danh sách điểm

**Không thể làm:**
- Tạo môn học mới
- Truy cập dữ liệu lớp khác

### 3.3. Nhân viên Đào tạo
**Có thể làm:**
- Quản lý thông tin sinh viên
- Tạo và quản lý môn học
- Tạo báo cáo thống kê
- Phân công giảng viên

**Không thể làm:**
- Nhập điểm cho sinh viên
- Cấu hình hệ thống

### 3.4. Quản trị viên
**Có thể làm:**
- Tạo và quản lý tài khoản người dùng
- Cấu hình thông số hệ thống
- Sao lưu và khôi phục dữ liệu
- Xem nhật ký hoạt động

---

## 4. DỮ LIỆU HỆ THỐNG

### 4.1. Dữ liệu sinh viên
- Thông tin cá nhân: mã sinh viên, họ tên, ngày sinh, email, số điện thoại
- Thông tin học tập: khóa học, ngành học, lớp, GPA

### 4.2. Dữ liệu môn học
- Thông tin môn học: mã môn, tên môn, số tín chỉ, mô tả
- Lịch học: thời gian, phòng học, giảng viên
- Danh sách sinh viên đăng ký

### 4.3. Dữ liệu điểm số
- Điểm thành phần: chuyên cần, giữa kỳ, cuối kỳ
- Điểm tổng kết và xếp loại
- Lịch sử điểm theo từng học kỳ

### 4.4. Dữ liệu chatbot
- Thông báo chính thức từ phòng Đào tạo
- Quy chế và văn bản hướng dẫn
- Lịch sử hội thoại người dùng
- Dữ liệu training cho AI model

---

## 5. LUỒNG HOẠT ĐỘNG CHÍNH

### 5.1. Quy trình đăng ký môn học
1. Sinh viên đăng nhập hệ thống
2. Sinh viên chọn chức năng "Đăng ký môn học"
3. Hệ thống hiển thị danh sách môn học có thể đăng ký
4. Sinh viên chọn môn học muốn đăng ký
5. Hệ thống kiểm tra điều kiện (môn tiên quyết, trùng lịch, số lượng)
6. Sinh viên xác nhận đăng ký
7. Hệ thống lưu thông tin và gửi thông báo

### 5.2. Quy trình nhập điểm
1. Giảng viên đăng nhập hệ thống
2. Giảng viên chọn lớp học cần nhập điểm
3. Hệ thống hiển thị danh sách sinh viên
4. Giảng viên nhập điểm cho từng sinh viên
5. Hệ thống tính điểm tổng kết
6. Giảng viên xác nhận và lưu điểm
7. Hệ thống cập nhật điểm cho sinh viên

### 5.3. Quy trình chat với AI
1. Sinh viên mở cửa sổ chat
2. Sinh viên nhập câu hỏi về thông báo đào tạo
3. AI phân tích câu hỏi
4. AI tìm kiếm thông tin từ cơ sở dữ liệu thông báo phòng Đào tạo
5. AI trả lời dựa trên thông tin chính thức
6. Sinh viên có thể hỏi tiếp hoặc kết thúc

---

