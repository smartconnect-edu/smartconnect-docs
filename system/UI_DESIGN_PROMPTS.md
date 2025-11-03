# 🎨 PROMPTS CHO AI THIẾT KẾ GIAO DIỆN

## Hướng dẫn sử dụng AI để sinh thiết kế giao diện cho Hệ thống Quản lý Đào tạo

---

## 📋 MỤC LỤC

1. [Giới thiệu](#giới-thiệu)
2. [AI Tools Recommended](#ai-tools-recommended)
3. [Base Prompt Template](#base-prompt-template)
4. [Prompts cho từng màn hình](#prompts-cho-từng-màn-hình)
5. [Prompts cho Components](#prompts-cho-components)
6. [Prompts cho Mobile Design](#prompts-cho-mobile-design)
7. [Tips & Best Practices](#tips--best-practices)

---

## 🎯 GIỚI THIỆU

### Mục đích
Document này cung cấp các prompt chi tiết để sử dụng AI tools (như v0.dev, Claude, ChatGPT, Midjourney) tạo thiết kế giao diện cho hệ thống.

### AI Tools phù hợp
- **v0.dev** (Vercel) - Recommend ⭐⭐⭐⭐⭐
- **Claude** (Anthropic) - Code + Design
- **ChatGPT-4** (OpenAI) - Code + Design
- **Midjourney** - UI Mockups
- **Uizard** - Figma designs
- **Galileo AI** - UI Generation

---

## 🛠️ AI TOOLS RECOMMENDED

### 1. v0.dev (Tốt nhất cho React/Next.js) ⭐

**Đặc điểm:**
- Sinh React code + Tailwind CSS
- Preview real-time
- Export code trực tiếp
- Hỗ trợ Shadcn UI

**Website:** https://v0.dev

---

### 2. Claude (Anthropic)

**Đặc điểm:**
- Hiểu context tốt
- Generate code chi tiết
- Explain design decisions

**Website:** https://claude.ai

---

### 3. ChatGPT-4

**Đặc điểm:**
- Multi-modal (text + image)
- DALL-E integration
- Code generation

**Website:** https://chat.openai.com

---

### 4. Midjourney (Cho mockups đẹp)

**Đặc điểm:**
- UI mockups chất lượng cao
- Nhiều styles
- Inspiration tốt

**Website:** https://midjourney.com

---

## 📐 BASE PROMPT TEMPLATE

### Template tổng quát

```
Hãy thiết kế giao diện [TÊN_MÀN_HÌNH] cho hệ thống quản lý đào tạo đại học với AI Chatbot.

**Yêu cầu chung:**
- Framework: React + TypeScript + Tailwind CSS
- UI Library: Shadcn UI
- Màu chủ đạo: [MÀU_CHỦ_ĐẠO]
- Style: Modern, clean, professional
- Responsive: Desktop first, mobile friendly
- Accessibility: WCAG 2.1 AA compliant

**Chức năng chính:**
[MÔ_TẢ_CHỨC_NĂNG]

**Components cần có:**
[DANH_SÁCH_COMPONENTS]

**User type:** [Student/Teacher/Admin]

**Gợi ý design:**
- Sử dụng cards cho từng section
- Icons từ lucide-react
- Animations mượt mà
- Loading states rõ ràng
- Error handling user-friendly

Hãy generate code React component hoàn chỉnh với Tailwind CSS và Shadcn UI.
```

---

## 🎨 PROMPTS CHO TỪNG MÀN HÌNH

### 1. DASHBOARD - Sinh viên

#### Prompt cho v0.dev / Claude:

```
Hãy thiết kế Dashboard cho Sinh viên trong hệ thống quản lý đào tạo đại học.

**Context:**
- User: Sinh viên đại học
- Mục đích: Xem tổng quan thông tin học tập

**Layout yêu cầu:**
1. Header: Avatar, tên sinh viên, mã SV, nút logout
2. Sidebar: Navigation menu (Dashboard, Lịch học, Điểm, Đăng ký HP, Thông báo, Chatbot)
3. Main content:
   - Welcome banner với tên sinh viên và GPA hiện tại
   - Grid 4 stat cards: GPA, Tín chỉ đã học, Tín chỉ còn lại, Điểm danh
   - Section "Lịch học hôm nay" (table với: Môn học, Giảng viên, Thời gian, Phòng)
   - Section "Thông báo mới nhất" (list 5 thông báo gần nhất)
   - Quick actions: Đăng ký học phần, Xem điểm, Chat với AI

**Technical:**
- Framework: React + TypeScript
- Styling: Tailwind CSS
- Components: Shadcn UI (Card, Table, Button, Badge)
- Icons: lucide-react
- Color scheme: 
  - Primary: Blue (#3B82F6)
  - Secondary: Slate (#64748B)
  - Success: Green (#10B981)
  - Warning: Amber (#F59E0B)

**Features:**
- Responsive design (mobile, tablet, desktop)
- Dark mode support
- Loading skeletons
- Hover effects
- Smooth transitions

Hãy tạo code React component hoàn chỉnh, chia thành nhiều components nhỏ (StatCard, ScheduleTable, NotificationList).
```

---

### 2. LỊCH HỌC (Schedule)

#### Prompt:

```
Thiết kế màn hình Lịch học cho Sinh viên với calendar view và list view.

**Features:**
1. Toggle giữa Calendar view và List view
2. Filter theo tuần/tháng/học kỳ
3. Mỗi lịch học hiển thị:
   - Tên môn học + mã môn
   - Giảng viên
   - Thời gian (giờ bắt đầu - kết thúc)
   - Phòng học + tòa nhà
   - Trạng thái điểm danh (nếu đã qua)
4. Click vào lịch → xem chi tiết (syllabus, tài liệu)
5. Sync với Google Calendar (button)

**Calendar view:**
- Dạng weekly calendar giống Google Calendar
- Các buổi học hiển thị dạng blocks màu sắc
- Hover hiển thị quick info
- Click mở modal chi tiết

**List view:**
- Table với columns: Thứ, Môn học, GV, Thời gian, Phòng, Hành động
- Sort theo ngày/môn học
- Search bar để tìm môn học

**Tech stack:**
- React + TypeScript + Tailwind CSS
- Shadcn UI
- FullCalendar hoặc custom calendar component
- Icons: lucide-react (Calendar, Clock, MapPin, User)

Hãy tạo code với cả Calendar view và List view, có thể toggle giữa 2 modes.
```

---

### 3. QUẢN LÝ ĐIỂM (Grades)

#### Prompt:

```
Thiết kế màn hình Quản lý Điểm số cho Sinh viên.

**Layout:**
1. Header: 
   - GPA tổng (lớn, nổi bật)
   - Filter học kỳ (dropdown)
   - Export PDF button
2. Summary cards:
   - Tổng tín chỉ đã học
   - Số môn đã qua
   - Số môn chưa qua
   - GPA học kỳ hiện tại
3. Bảng điểm:
   - Columns: Mã HP, Tên HP, Tín chỉ, Điểm CC, Điểm BT, Điểm GK, Điểm CK, Tổng, Điểm chữ, Trạng thái
   - Color coding: 
     - Xanh lá: Đạt (≥5.0)
     - Đỏ: Không đạt (<5.0)
     - Xám: Chưa có điểm
   - Sort theo: Tên môn, Điểm, Học kỳ
4. GPA Chart:
   - Line chart hiển thị GPA theo từng học kỳ
   - So sánh với GPA trung bình khoa

**Components cần có:**
- GPA Badge (lớn, màu sắc theo thang điểm)
- Grade Table (responsive, sortable)
- Grade Chart (Chart.js hoặc Recharts)
- Export button (download PDF transcript)

**Tech:**
- React + TypeScript + Tailwind CSS
- Shadcn UI (Table, Card, Badge, Select)
- Recharts cho chart
- jsPDF cho export

Hãy tạo component với animations mượt mà khi hover vào từng môn học.
```

---

### 4. ĐĂNG KÝ HỌC PHẦN (Course Registration)

#### Prompt:

```
Thiết kế màn hình Đăng ký Học phần cho Sinh viên.

**Flow:**
1. Chọn học kỳ đăng ký
2. Hiển thị danh sách học phần khả dụng
3. Filter/Search học phần
4. Thêm vào giỏ
5. Kiểm tra xung đột lịch
6. Xác nhận đăng ký

**Layout:**
- Left sidebar: Giỏ đăng ký (cart)
  - List các HP đã chọn
  - Tổng tín chỉ
  - Nút "Xác nhận đăng ký"
  - Preview lịch học
- Main content:
  - Search bar + Filters (Khoa, Ngành, Loại HP)
  - Course list (cards hoặc table)
  - Mỗi course card:
    - Mã HP + Tên HP
    - Tín chỉ
    - Giảng viên
    - Lịch học
    - Số chỗ: 30/50 (progress bar)
    - Nút "Thêm vào giỏ"
    - Badge: "Bắt buộc" / "Tự chọn" / "Đủ điều kiện" / "Thiếu tiên quyết"

**Validation:**
- Kiểm tra trùng lịch (highlight màu đỏ)
- Kiểm tra học phần tiên quyết
- Kiểm tra số tín chỉ tối đa
- Real-time validation

**Tech:**
- React + TypeScript + Tailwind CSS
- Shadcn UI (Card, Dialog, Progress, Badge)
- React Hook Form cho validation
- Zustand hoặc React Context cho cart state

**Animations:**
- Smooth add to cart animation
- Conflict shake animation
- Success confetti khi đăng ký thành công

Hãy tạo component với UX tốt nhất, validation rõ ràng, và animations đẹp.
```

---

### 5. AI CHATBOT INTERFACE

#### Prompt:

```
Thiết kế giao diện AI Chatbot cho Sinh viên, tích hợp RAG system.

**Layout:**
- Full screen chat interface (có thể thu gọn thành widget)
- Header:
  - Title: "AI Assistant 🤖"
  - Subtitle: "Hỏi đáp về đào tạo, quy chế, học phần..."
  - Nút thu gọn/đóng
  - Nút new chat
- Chat history sidebar (có thể ẩn):
  - List các phiên chat trước
  - Timestamp
  - Title tự động từ chat đầu tiên
- Main chat area:
  - Messages (user + assistant)
  - Typing indicator
  - Suggested questions (chips)
  - Source references (khi AI trả lời)
- Input area:
  - Text input với auto-resize
  - Send button
  - Voice input button
  - File upload button (hỗ trợ upload ảnh quy chế)

**Message Design:**
- User message: Căn phải, background xanh nhạt
- AI message: Căn trái, background trắng, avatar AI
- Code blocks: Syntax highlighting
- Tables: Responsive table format
- Source citations: Collapsible chips với document name

**Features:**
- Markdown rendering (bold, italic, lists, code)
- Copy message button
- Regenerate response button
- Thumbs up/down feedback
- Loading animation (typing dots)
- Streaming response (text hiện dần)

**Suggested questions:**
- "Quy chế đào tạo tín chỉ là gì?"
- "Cách tính GPA như thế nào?"
- "Điều kiện tốt nghiệp?"
- "Lịch thi học kỳ 2024-1?"

**Tech:**
- React + TypeScript + Tailwind CSS
- Shadcn UI (ScrollArea, Button, Textarea)
- react-markdown cho render markdown
- react-syntax-highlighter cho code blocks
- Auto-scroll to bottom
- LocalStorage cho chat history

**Design inspiration:**
- ChatGPT interface
- Claude.ai interface
- Notion AI

Hãy tạo component đẹp, UX tốt, với streaming response animation.
```

---

### 6. DASHBOARD - Giảng viên

#### Prompt:

```
Thiết kế Dashboard cho Giảng viên trong hệ thống quản lý đào tạo.

**User:** Giảng viên đại học

**Layout:**
1. Header: Avatar, tên GV, mã GV, khoa
2. Sidebar Navigation:
   - Dashboard
   - Lớp học của tôi
   - Chấm điểm
   - Điểm danh
   - Tài liệu giảng dạy
   - Lịch giảng
   - Thông báo
3. Main content:
   - Welcome banner
   - Stats cards:
     - Số lớp đang dạy
     - Tổng số sinh viên
     - Bài tập chưa chấm
     - Lịch dạy hôm nay
   - Section "Lớp học hiện tại":
     - Cards cho từng lớp
     - Mỗi card: Tên môn, Mã lớp, Số SV, Học kỳ, Progress (%)
     - Quick actions: Điểm danh, Chấm điểm, Xem danh sách
   - Section "Lịch dạy tuần này":
     - Mini calendar với các buổi dạy
   - Section "Thống kê nhanh":
     - Chart: Phân bố điểm các lớp
     - Chart: Tỷ lệ điểm danh

**Components:**
- ClassCard component (có progress bar)
- MiniCalendar component
- StatsChart component

**Tech:**
- React + TypeScript + Tailwind CSS
- Shadcn UI
- Recharts cho charts
- lucide-react cho icons

**Color scheme:**
- Primary: Indigo (#6366F1)
- Secondary: Purple (#A855F7)

Hãy tạo dashboard professional, data-driven với charts đẹp.
```

---

### 7. CHẤM ĐIỂM - Giảng viên

#### Prompt:

```
Thiết kế màn hình Chấm điểm cho Giảng viên.

**Flow:**
1. Chọn lớp học
2. Chọn loại điểm (Chuyên cần, Bài tập, Giữa kỳ, Cuối kỳ)
3. Hiển thị danh sách SV
4. Nhập điểm (inline editing hoặc bulk import)
5. Lưu điểm

**Layout:**
- Header:
  - Breadcrumb: Lớp học > Chấm điểm
  - Dropdowns: Chọn lớp, Chọn loại điểm
  - Actions: Import Excel, Export Excel, Lưu tất cả
- Table:
  - Columns: STT, MSSV, Họ tên, Điểm, Ghi chú, Trạng thái
  - Inline editing (click để edit)
  - Color coding:
    - Đỏ: 0-4
    - Vàng: 4-7
    - Xanh: 7-10
  - Auto-calculate điểm chữ
  - Validation: 0-10, số thập phân
- Summary panel (right sidebar):
  - Điểm trung bình lớp
  - Điểm cao nhất/thấp nhất
  - Phân bố điểm (histogram)
  - Số SV chưa có điểm

**Features:**
- Bulk edit: Select multiple → nhập điểm hàng loạt
- Import từ Excel template
- Export kết quả
- Auto-save (debounced)
- Undo/Redo
- Search/Filter sinh viên

**Tech:**
- React + TypeScript + Tailwind CSS
- Shadcn UI (Table, Input, Select)
- React Hook Form
- xlsx library (import/export Excel)
- Recharts cho histogram

**Validation:**
- Real-time validation
- Highlight invalid inputs
- Prevent save nếu có lỗi

Hãy tạo table với inline editing mượt mà, validation tốt.
```

---

### 8. ĐIỂM DANH - Giảng viên

#### Prompt:

```
Thiết kế màn hình Điểm danh cho Giảng viên.

**Layout:**
- Header:
  - Chọn lớp học
  - Chọn buổi học (date picker)
  - Chọn tất cả / Bỏ chọn tất cả
  - Nút "Lưu điểm danh"
- Student grid:
  - Dạng cards với avatar
  - Mỗi card:
    - Avatar sinh viên
    - Tên + MSSV
    - Checkbox hoặc toggle buttons:
      - ✅ Có mặt (xanh)
      - ❌ Vắng (đỏ)
      - 🕐 Muộn (vàng)
      - 📋 Phép (xanh nhạt)
  - Quick action: Tap để toggle status
- Right sidebar:
  - Summary:
    - Tổng số SV
    - Có mặt: X
    - Vắng: Y
    - Muộn: Z
    - Có phép: W
  - Attendance history (mini chart)
- Bottom: Ghi chú chung cho buổi học

**UX:**
- Fast tap/click để đánh dấu
- Keyboard shortcuts (Space, Enter)
- Visual feedback rõ ràng
- Toast notification khi save

**Mobile friendly:**
- Responsive grid
- Swipe actions
- Large touch targets

**Tech:**
- React + TypeScript + Tailwind CSS
- Shadcn UI (Card, Toggle, Calendar)
- Framer Motion cho animations
- Optimistic UI updates

**Bonus:**
- Face recognition integration (upload ảnh → tự điểm danh)
- QR code check-in cho SV

Hãy tạo UI nhanh gọn, dễ dàng điểm danh nhiều SV.
```

---

### 9. DASHBOARD - Admin

#### Prompt:

```
Thiết kế Dashboard cho Admin/Quản trị viên hệ thống.

**User:** Admin phòng đào tạo

**Layout:**
1. Header: Logo, tên Admin, notifications, profile menu
2. Sidebar:
   - Dashboard
   - Quản lý người dùng
   - Quản lý khóa học
   - Quản lý lớp học
   - Quản lý học kỳ
   - Thống kê & Báo cáo
   - Cài đặt hệ thống
3. Main Dashboard:
   - Top stats (4 cards):
     - Tổng số sinh viên
     - Tổng số giảng viên
     - Tổng số lớp học kỳ này
     - Tổng số khóa học
   - Charts section:
     - Pie chart: Phân bố sinh viên theo khoa
     - Bar chart: Số lớp học qua các học kỳ
     - Line chart: Tỷ lệ tốt nghiệp 5 năm gần nhất
   - Recent activities:
     - Table: Hoạt động gần đây (đăng ký HP, chấm điểm, etc)
   - Quick actions:
     - Tạo học kỳ mới
     - Thêm người dùng
     - Mở đăng ký học phần
     - Export báo cáo

**Style:**
- Professional, data-heavy
- Dark mode friendly
- Glass morphism effects
- Smooth animations

**Tech:**
- React + TypeScript + Tailwind CSS
- Shadcn UI
- Recharts / Chart.js
- Framer Motion

**Color scheme:**
- Primary: Violet (#8B5CF6)
- Secondary: Fuchsia (#D946EF)
- Dark mode với gradient backgrounds

Hãy tạo admin dashboard hiện đại, nhiều charts, professional.
```

---

### 10. QUẢN LÝ NGƯỜI DÙNG - Admin

#### Prompt:

```
Thiết kế màn hình Quản lý Người dùng cho Admin.

**Features:**
1. User table với CRUD operations
2. Filter theo role (Sinh viên/Giảng viên/Admin)
3. Search (tên, email, mã)
4. Bulk actions (delete, activate, deactivate)
5. Add/Edit user modal
6. User detail sidebar

**Layout:**
- Header:
  - Title: "Quản lý Người dùng"
  - Search bar (global search)
  - Filters: Role, Status, Faculty
  - Button: "+ Thêm người dùng"
  - Button: "Import Excel"
- Table:
  - Columns:
    - Checkbox (select)
    - Avatar + Tên
    - Email
    - Mã (MSSV/MSGV)
    - Role (badge)
    - Khoa/Ngành
    - Trạng thái (active/inactive toggle)
    - Actions (Edit, Delete, View details)
  - Pagination
  - Sort by columns
- Bulk action bar (khi select):
  - "X items selected"
  - Actions: Activate, Deactivate, Delete, Export

**Add/Edit User Modal:**
- Form fields:
  - Username*
  - Email*
  - Full name*
  - Phone
  - Role* (dropdown)
  - Faculty/Major (conditional)
  - Avatar upload
  - Password (khi add mới)
- Validation real-time
- Submit button

**User Detail Sidebar:**
- Slide from right
- Full user info
- Activity log
- Associated classes/courses
- Edit button

**Tech:**
- React + TypeScript + Tailwind CSS
- Shadcn UI (Table, Dialog, Sheet, Select)
- React Hook Form + Zod validation
- TanStack Table cho advanced table
- React Query cho data fetching

Hãy tạo table powerful với sorting, filtering, pagination đầy đủ.
```

---

## 🧩 PROMPTS CHO COMPONENTS

### 1. Stat Card Component

#### Prompt:

```
Tạo StatCard component cho dashboard.

**Props:**
- title: string (vd: "GPA")
- value: number | string (vd: 3.45)
- icon: ReactNode
- trend?: "up" | "down" | "neutral"
- trendValue?: string (vd: "+0.12")
- color?: "blue" | "green" | "red" | "yellow"

**Design:**
- Card với rounded corners
- Icon ở góc trên phải (trong circle có màu)
- Title ở trên, nhỏ, màu xám
- Value to, đậm, màu chính
- Trend indicator (mũi tên + % change)
- Hover effect: nhẹ nhàng nâng lên (shadow)
- Gradient background nhẹ

**Tech:**
- React + TypeScript + Tailwind CSS
- Shadcn UI Card
- lucide-react icons
- Framer Motion cho hover animation

Hãy tạo component reusable, đẹp, với TypeScript interface đầy đủ.
```

---

### 2. Notification Badge

#### Prompt:

```
Tạo NotificationBadge component.

**Features:**
- Hiển thị số thông báo chưa đọc
- Click mở dropdown với danh sách notifications
- Mark as read
- Mark all as read
- Realtime updates (polling hoặc WebSocket)

**Dropdown design:**
- Max height: 400px, scrollable
- Mỗi notification item:
  - Icon theo type (info, warning, success, error)
  - Title (bold nếu chưa đọc)
  - Message preview (truncate)
  - Timestamp (relative: "2 phút trước")
  - Dot indicator (chưa đọc)
- Footer: "Xem tất cả" link

**Tech:**
- React + TypeScript + Tailwind CSS
- Shadcn UI (Popover, ScrollArea)
- date-fns cho relative time
- React Query cho polling

Hãy tạo component với animations mượt, UX tốt.
```

---

### 3. File Upload Component

#### Prompt:

```
Tạo FileUpload component với drag & drop.

**Features:**
- Drag & drop area
- Click to browse
- Multiple files support
- File type validation (pdf, doc, png, jpg)
- File size limit (5MB)
- Progress bar khi upload
- Preview thumbnails (nếu là ảnh)
- Remove file button

**Design:**
- Dashed border khi idle
- Solid border + highlight khi drag over
- List uploaded files dưới upload area
- Mỗi file item:
  - Icon theo file type
  - Filename
  - File size
  - Progress bar (khi uploading)
  - Remove button

**Tech:**
- React + TypeScript + Tailwind CSS
- react-dropzone
- Shadcn UI (Progress)
- axios cho upload với progress

Hãy tạo component đẹp, validation tốt, UX mượt.
```

---

## 📱 PROMPTS CHO MOBILE DESIGN

### 1. Mobile Dashboard

#### Prompt:

```
Thiết kế Mobile Dashboard cho Sinh viên (iOS/Android).

**Layout:**
- Bottom tab navigation (4 tabs):
  - Home (Dashboard)
  - Schedule (Lịch học)
  - Grades (Điểm)
  - Profile (Hồ sơ)
- Header:
  - Avatar (left)
  - Notifications bell (right)
  - Title (center)
- Main content (scrollable):
  - Welcome card với GPA
  - Quick stats (2x2 grid)
  - Today's schedule (horizontal scrollable cards)
  - Recent notifications (list)

**Design:**
- Touch-friendly (min 44x44pt tap targets)
- Pull to refresh
- Bottom sheet cho quick actions
- Haptic feedback

**Tech:**
- React Native + TypeScript
- NativeWind (Tailwind for RN)
- React Navigation
- Reanimated cho animations

Hoặc dùng:
- Flutter + Dart
- SwiftUI (iOS)
- Jetpack Compose (Android)

Hãy tạo mobile UI native, mượt mà, UX tốt.
```

---

### 2. Mobile Chatbot

#### Prompt:

```
Thiết kế Mobile AI Chatbot interface.

**Layout:**
- Full screen chat
- Header:
  - Back button
  - Title: "AI Assistant"
  - Menu (3 dots)
- Chat messages:
  - Auto-scroll to bottom
  - Bubble design (iOS/Android style)
  - Timestamp (grouped)
- Input bar (sticky bottom):
  - Text input
  - Send button
  - Voice input button
  - Emoji button

**Features:**
- Swipe message để reply
- Long press để copy
- Typing indicator
- Voice input
- Quick replies (chips)

**Tech:**
- React Native
- Gifted Chat library
- Voice recognition

Hãy tạo chat UI giống iMessage/WhatsApp, professional.
```

---

## 💡 TIPS & BEST PRACTICES

### 1. Khi dùng v0.dev

```
✅ DO:
- Mô tả chi tiết layout và components
- Đề cập Shadcn UI components cụ thể
- Nói rõ color scheme
- Yêu cầu TypeScript
- Đề cập responsive design

❌ DON'T:
- Prompt quá ngắn
- Không nói rõ framework
- Quên đề cập icons library
```

**Example prompt tốt:**
```
Create a modern student dashboard using React, TypeScript, and Tailwind CSS with Shadcn UI components. 

Include:
- Header with avatar and notifications (Bell icon from lucide-react)
- 4 stat cards showing GPA, Credits, Attendance, Courses (use Card component)
- Schedule table with today's classes (use Table component)
- Quick action buttons (use Button component)

Color scheme: Blue (#3B82F6) primary, Slate secondary.
Make it responsive for mobile and desktop.
```

---

### 2. Iterate & Refine

**Workflow:**
1. Generate lần 1 với base prompt
2. Review kết quả
3. Refine prompt với feedback cụ thể
4. Generate lại

**Example feedback prompt:**
```
Tốt lắm! Bây giờ hãy:
1. Thêm hover effects cho stat cards
2. Thay Table component bằng DataTable với sorting
3. Thêm dark mode toggle
4. Cải thiện responsive cho mobile (stack cards vertically)
```

---

### 3. Component-First Approach

**Strategy:**
1. Thiết kế components nhỏ trước (Button, Card, Input)
2. Kết hợp thành features (LoginForm, UserProfile)
3. Cuối cùng: Full pages (Dashboard, Settings)

**Lợi ích:**
- Reusable
- Dễ maintain
- Consistent design

---

### 4. Sử dụng Design Systems

**Recommend:**
- Shadcn UI (best cho React)
- Material UI
- Ant Design
- Chakra UI

**Prompt template:**
```
Sử dụng [DESIGN_SYSTEM] để tạo [COMPONENT].
Follow design system guidelines và accessibility standards.
```

---

### 5. Accessibility (A11y)

**Luôn nhắc AI:**
```
Ensure WCAG 2.1 AA compliance:
- Proper ARIA labels
- Keyboard navigation
- Color contrast ratios
- Screen reader support
- Focus indicators
```

---

## 🎨 MÀU SẮC & THEME

### Color Palette Recommend

```
**Primary Colors:**
- Blue: #3B82F6 (Sinh viên)
- Indigo: #6366F1 (Giảng viên)
- Violet: #8B5CF6 (Admin)

**Semantic Colors:**
- Success: #10B981 (Green)
- Warning: #F59E0B (Amber)
- Error: #EF4444 (Red)
- Info: #3B82F6 (Blue)

**Neutral Colors:**
- Slate 50-900 (Tailwind)

**Gradients:**
- Primary: from-blue-500 to-indigo-600
- Success: from-green-400 to-emerald-600
- Warm: from-orange-400 to-pink-600
```

---

## 📦 COMPLETE PROMPT EXAMPLES

### Example 1: Full Dashboard (v0.dev)

```
Create a complete Student Dashboard for a university education management system.

**Tech Stack:**
- React 18 + TypeScript
- Tailwind CSS
- Shadcn UI components
- lucide-react icons

**Layout:**
1. Sidebar (240px fixed):
   - Logo at top
   - Navigation items:
     - Dashboard (Home icon)
     - Schedule (Calendar icon)
     - Grades (Award icon)
     - Register (BookOpen icon)
     - Notifications (Bell icon)
     - Chatbot (MessageSquare icon)
   - User profile at bottom (Avatar + name + logout)

2. Main Content:
   - Header: Welcome message + search bar + notification bell
   - Stats Grid (4 cards):
     - GPA: 3.45/4.0 (green, TrendingUp icon)
     - Credits: 98/120 (blue, BookOpen icon)
     - Attendance: 92% (yellow, Calendar icon)
     - Courses: 6 (purple, GraduationCap icon)
   - Today's Schedule:
     - Table with columns: Time, Course, Teacher, Room
     - 3-4 sample rows
     - Badge for status (Upcoming, In Progress, Completed)
   - Recent Notifications:
     - List of 4 notifications
     - Icon + title + time
     - Unread badge

**Design:**
- Modern, clean, professional
- Primary color: Blue (#3B82F6)
- Rounded corners (rounded-lg)
- Shadows for depth
- Hover effects on interactive elements
- Responsive (mobile: stack vertically)

**Features:**
- Dark mode support (use next-themes)
- Smooth transitions
- Loading skeletons
- Empty states

Generate complete, production-ready code with:
- Proper TypeScript types
- Reusable components
- Responsive design
- Comments explaining key sections
```

---

### Example 2: AI Chatbot (Claude)

```
Design and implement a modern AI Chatbot interface for students to ask questions about university regulations, course information, and academic policies.

**Requirements:**

1. **Layout:**
   - Full-screen chat interface (can be minimized to floating button)
   - Header with title, subtitle, and controls
   - Sidebar for chat history (collapsible)
   - Main chat area with messages
   - Input area at bottom

2. **Message Types:**
   - User messages: right-aligned, blue background
   - AI responses: left-aligned, white background with AI avatar
   - System messages: centered, gray, italic
   - Markdown support (bold, italic, lists, code blocks)
   - Source citations (collapsible chips showing referenced documents)

3. **Features:**
   - Suggested questions as clickable chips
   - Streaming responses (text appears gradually)
   - Syntax highlighting for code blocks
   - Copy message button
   - Regenerate response button
   - Thumbs up/down feedback
   - Voice input support
   - File upload (images of documents)

4. **Chat History:**
   - List previous sessions
   - Auto-generated titles
   - Timestamps
   - Delete/rename options
   - Search within history

5. **Technical Stack:**
   - React + TypeScript
   - Tailwind CSS
   - Shadcn UI (ScrollArea, Textarea, Button, Popover)
   - react-markdown for rendering
   - react-syntax-highlighter for code
   - framer-motion for animations

6. **UX Details:**
   - Auto-scroll to latest message
   - Loading animation (typing dots)
   - Error handling with retry
   - Offline detection
   - LocalStorage for persistence
   - Keyboard shortcuts (Enter to send, Shift+Enter for newline)

7. **Design:**
   - Modern, clean like ChatGPT/Claude
   - Smooth animations
   - Accessibility compliant
   - Mobile responsive
   - Dark mode support

Please provide:
- Complete React components
- TypeScript interfaces
- Tailwind CSS styling
- Component composition
- State management approach
- Example usage

Include comments explaining the code structure and any complex logic.
```

---

## 📚 RESOURCES

### Design Inspiration
- **Dribbble:** https://dribbble.com/tags/education-dashboard
- **Behance:** https://www.behance.net/search/projects?search=university%20dashboard
- **UI8:** https://ui8.net
- **Mobbin:** https://mobbin.com (mobile designs)

### Component Libraries
- **Shadcn UI:** https://ui.shadcn.com
- **Aceternity UI:** https://ui.aceternity.com
- **Magic UI:** https://magicui.design

### Color Tools
- **Coolors:** https://coolors.co
- **Tailwind Colors:** https://tailwindcss.com/docs/customizing-colors

### Icon Libraries
- **Lucide:** https://lucide.dev
- **Heroicons:** https://heroicons.com
- **Phosphor:** https://phosphoricons.com

---

## ✅ CHECKLIST KHI GENERATE

Trước khi submit prompt, check:

- [ ] Đã nói rõ framework (React/Vue/Angular/Svelte)
- [ ] Đã nói rõ styling (Tailwind/CSS/SCSS)
- [ ] Đã đề cập UI library (Shadcn/MUI/Ant)
- [ ] Đã nói rõ icons library (lucide-react)
- [ ] Đã mô tả layout chi tiết
- [ ] Đã nói rõ màu sắc chủ đạo
- [ ] Đã đề cập responsive design
- [ ] Đã yêu cầu TypeScript (nếu cần)
- [ ] Đã nói rõ features cụ thể
- [ ] Đã đề cập accessibility
- [ ] Đã yêu cầu dark mode (nếu cần)
- [ ] Đã nói rõ animations/transitions

---

## 🎯 WORKFLOW RECOMMEND

### Step-by-step process:

```
1. Research & Planning
   ├─ Xem design inspiration
   ├─ List components cần thiết
   └─ Sketch wireframes (paper/Figma)

2. Generate Components (nhỏ → lớn)
   ├─ Base components (Button, Card, Input)
   ├─ Feature components (UserCard, StatCard)
   └─ Page components (Dashboard, Settings)

3. Generate với AI
   ├─ Viết prompt chi tiết
   ├─ Generate lần 1
   ├─ Review & refine
   └─ Generate lại

4. Integration
   ├─ Copy code vào project
   ├─ Test components
   ├─ Fix bugs/styling
   └─ Add real data

5. Polish
   ├─ Add animations
   ├─ Improve responsive
   ├─ Test accessibility
   └─ Dark mode
```

---

**Good luck với việc generate UI designs! 🚀✨**

**Version:** 1.0  
**Updated:** 03/11/2025

