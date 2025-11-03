# 🎓 PROMPT THIẾT KẾ GIAO DIỆN HOÀN CHỈNH - SINH VIÊN

## Copy prompt dưới đây và paste vào AI tool để có thiết kế đầy đủ

---

## 📋 CÁCH SỬ DỤNG

### Option 1: v0.dev (Recommend - Code + Preview) ⭐⭐⭐⭐⭐
1. Truy cập: https://v0.dev
2. Copy **PROMPT CHO V0.DEV** bên dưới
3. Paste vào v0.dev
4. Click "Generate"
5. Xem preview và export code

### Option 2: Midjourney (Mockup Design)
1. Join Discord Midjourney
2. Copy **PROMPT CHO MIDJOURNEY** bên dưới
3. Paste vào Discord channel
4. Nhận 4 designs đẹp

### Option 3: ChatGPT-4 / Claude
1. Truy cập: https://chat.openai.com hoặc https://claude.ai
2. Copy **PROMPT CHO CHATGPT/CLAUDE** bên dưới
3. Generate từng màn hình
4. Request refinements nếu cần

---

# 🚀 PROMPT CHO V0.DEV (REACT CODE + PREVIEW)

## Copy toàn bộ prompt này:

```
Create a complete Student Portal UI for a University Education Management System with AI Chatbot integration.

**TECH STACK:**
- Framework: React 18 + TypeScript
- Styling: Tailwind CSS
- UI Library: Shadcn UI (latest version)
- Icons: lucide-react
- Charts: Recharts
- Animations: Framer Motion
- State Management: Zustand or React Context

**COLOR SCHEME:**
- Primary: Blue #3B82F6 (blue-500)
- Secondary: Slate #64748B (slate-500)
- Success: Green #10B981 (green-500)
- Warning: Amber #F59E0B (amber-500)
- Error: Red #EF4444 (red-500)
- Background: White #FFFFFF / Gray #F8FAFC (slate-50)
- Text Primary: #0F172A (slate-900)
- Text Secondary: #64748B (slate-500)

---

## 1. LAYOUT STRUCTURE

**Main Layout:**
- Left Sidebar (240px fixed, collapsible on mobile)
- Top Header (64px height)
- Main Content Area (dynamic)
- Right Panel (optional, for quick actions)
- Bottom Navigation (mobile only)

**Responsive Breakpoints:**
- Mobile: < 768px (Bottom nav, collapsed sidebar)
- Tablet: 768px - 1024px (Icon-only sidebar)
- Desktop: > 1024px (Full sidebar)

---

## 2. SIDEBAR NAVIGATION

**Components:**
- Logo + University Name at top (h-16)
- Navigation Menu Items:
  1. 🏠 Dashboard (Home icon)
  2. 📅 Lịch học (Calendar icon)
  3. 🎓 Điểm số (Award icon)
  4. 📚 Đăng ký học phần (BookOpen icon)
  5. 📋 Điểm danh (ClipboardCheck icon)
  6. 📄 Tài liệu (FileText icon)
  7. 🔔 Thông báo (Bell icon with badge)
  8. 🤖 AI Chatbot (MessageSquare icon)
- User Profile at bottom:
  - Avatar (40x40)
  - Name + Student Code
  - Logout button

**Design:**
- Dark background (#1E293B slate-800)
- Active item: Blue highlight + rounded-lg
- Hover effects: Lighter shade
- Icons: 20px size
- Font: Medium weight for active, regular for others

---

## 3. DASHBOARD (Main Screen)

**Header Section:**
- Welcome message: "Chào mừng, [Tên sinh viên] 👋"
- Subtitle: Mã SV: [Student Code] | Ngành: [Major]
- Search bar (right side): Global search (courses, teachers, rooms)
- Notifications bell (badge with unread count)
- Profile dropdown

**Stats Grid (4 Cards - 2x2 on desktop, stack on mobile):**

Card 1 - GPA:
- Icon: TrendingUp (in circle, green background)
- Label: "GPA Tích lũy"
- Value: 3.45 / 4.0 (large, bold)
- Trend: +0.12 vs học kỳ trước (green arrow up)
- Progress bar: Fill based on GPA

Card 2 - Credits:
- Icon: BookOpen (blue circle)
- Label: "Tín chỉ"
- Value: 98 / 120 (bold)
- Subtitle: "82% hoàn thành"
- Progress bar: 82% filled

Card 3 - Attendance:
- Icon: Calendar (amber circle)
- Label: "Điểm danh"
- Value: 92%
- Subtitle: "46/50 buổi có mặt"
- Small chart: Mini bar chart

Card 4 - Current Courses:
- Icon: GraduationCap (purple circle)
- Label: "Học phần hiện tại"
- Value: 6 môn
- Subtitle: "18 tín chỉ"

**Design for Stats Cards:**
- White background, rounded-lg
- Shadow: shadow-md
- Padding: p-6
- Hover: shadow-lg transition
- Icon: Top right corner, 48x48 circle with light background

**Section: Lịch học hôm nay**
- Title: "Lịch học hôm nay" + date (Thứ 2, 03/11/2025)
- Table component (Shadcn Table):
  - Columns: Thời gian | Môn học | Giảng viên | Phòng | Trạng thái
  - Sample rows (3-4):
    - 07:00 - 09:00 | Lập trình Web | TS. Nguyễn Văn A | P.302 - A3 | Sắp diễn ra (blue badge)
    - 09:30 - 11:30 | Cơ sở dữ liệu | PGS. Trần Thị B | P.401 - B2 | Đang diễn ra (green badge)
    - 13:00 - 15:00 | Trí tuệ nhân tạo | TS. Lê Văn C | P.205 - C1 | Sắp diễn ra (blue badge)
  - Each row hoverable
  - Click row → Modal with class details
- Empty state: "Không có lịch học hôm nay" (if no classes)

**Section: Thông báo gần đây**
- Title: "Thông báo" + "Xem tất cả" link
- List of 5 notifications:
  - Each item:
    - Icon (based on type: Info, Warning, Success)
    - Title (bold if unread)
    - Content preview (truncated)
    - Timestamp: "2 giờ trước"
    - Unread indicator (blue dot)
- Design: Card with divide-y between items

**Quick Actions (3 buttons in row):**
- 📚 Đăng ký học phần (Blue button)
- 🎓 Xem bảng điểm (Green button)
- 🤖 Chat với AI (Purple button with gradient)

---

## 4. LỊCH HỌC SCREEN

**Header:**
- Title: "Lịch học"
- View Toggle: Calendar view | List view (tabs)
- Filter: Dropdown (Học kỳ, Tuần, Tháng)
- Export button: "Xuất lịch" (download ICS)

**Calendar View:**
- Weekly calendar (Monday - Sunday)
- Time slots: 7:00 - 17:00 (vertical)
- Class blocks:
  - Background: Blue gradient
  - Content: Course name, Teacher, Room
  - Height based on duration
  - Rounded corners
  - Click → Modal with details
- Current time indicator (red line)
- Today column highlighted

**List View:**
- Accordion grouped by day
- Each day section:
  - Day header: "Thứ 2 - 04/11/2025"
  - Class cards:
    - Time badge (left)
    - Course name (large)
    - Teacher + Room (small, gray)
    - Attendance status (if applicable)
- Sort options: Date, Course name

**Class Detail Modal:**
- Course code + name
- Teacher info (avatar, name, email, phone)
- Schedule: Days, Time, Room
- Syllabus link
- Materials link
- Attendance history (mini table)
- Actions: View materials, Contact teacher

---

## 5. ĐIỂM SỐ SCREEN

**Header:**
- Large GPA Display (center):
  - Value: 3.45 / 4.0
  - Letter grade: A (badge)
  - Rank: Top 10% (if applicable)
- Semester filter (dropdown)
- Export transcript button (PDF)

**Summary Cards (3 cards in row):**
1. Tổng tín chỉ: 98 / 120
2. Môn đã qua: 24 môn
3. GPA học kỳ: 3.52

**Grades Table:**
- Shadcn DataTable with:
  - Columns: Mã HP | Tên học phần | TC | Điểm CC | Điểm BT | Điểm GK | Điểm CK | Tổng | Chữ | Trạng thái
  - Sample data (8-10 rows):
    - CS101 | Lập trình Web | 3 | 9.0 | 8.5 | 9.0 | 9.5 | 9.1 | A | Đạt (green)
    - CS102 | Cơ sở dữ liệu | 3 | 8.0 | 8.0 | 7.5 | 8.5 | 8.1 | B+ | Đạt (green)
    - CS103 | Trí tuệ nhân tạo | 3 | - | - | - | - | - | - | Chưa có (gray)
  - Color coding:
    - Green row: Score ≥ 8.0
    - Yellow row: 6.5 ≤ Score < 8.0
    - Red row: Score < 5.0 (Không đạt)
    - Gray row: No score yet
  - Sortable columns
  - Search bar

**GPA Trend Chart:**
- Line chart (Recharts)
- X-axis: Semesters (HK1-2023, HK2-2023, HK1-2024, HK2-2024)
- Y-axis: GPA (0 - 4.0)
- Two lines:
  - Your GPA (blue)
  - Average GPA (gray dashed)
- Tooltip on hover
- Responsive

---

## 6. ĐĂNG KÝ HỌC PHẦN SCREEN

**Layout: Two columns**

**Left Sidebar (Cart - 320px):**
- Header: "Giỏ đăng ký" + Badge with count
- List of selected courses:
  - Each item:
    - Course code + name
    - Credits
    - Schedule
    - Remove button (X)
- Summary:
  - Tổng tín chỉ: 15 / 24
  - Progress bar
- Conflict warning (if any): Red alert box
- Confirm button (large, blue)
- Clear all button

**Main Content:**
- Search bar + Filters:
  - Search: By course name/code
  - Filters: Khoa, Loại HP (Bắt buộc/Tự chọn), Giảng viên
  - Sort: Tên, Tín chỉ, Số chỗ trống
- Course Cards Grid (2-3 columns):
  - Each card:
    - Course code (badge)
    - Course name (large, bold)
    - Credits badge
    - Teacher name + avatar
    - Schedule (compact): T2: 7-9, T4: 9-11
    - Room: P.302 - A3
    - Capacity: Progress bar "30/50" with percentage
    - Status badges:
      - "Bắt buộc" (blue)
      - "Tự chọn" (gray)
      - "Đủ điều kiện" (green check)
      - "Thiếu tiên quyết" (red X, disabled)
      - "Đầy" (red, disabled)
    - Add button (+ Thêm vào giỏ) or Disabled state
  - Hover: shadow-lg, scale-105
  - Click Add: Animation (fly to cart)

**Conflict Detection:**
- When conflict: Shake animation on conflicting items
- Red border on conflict courses
- Alert modal: "Trùng lịch với [Course name]"

**Success Modal (after confirm):**
- Checkmark animation
- "Đăng ký thành công!"
- List of registered courses
- Confetti animation 🎉

---

## 7. ĐIỂM DANH SCREEN

**View: Calendar + Statistics**

**Header:**
- Title: "Điểm danh"
- Course filter dropdown
- Month picker

**Attendance Calendar:**
- Month view calendar
- Each day cell shows:
  - Date
  - Icons for attendance:
    - ✅ Present (green)
    - ❌ Absent (red)
    - 🕐 Late (yellow)
    - 📋 Excused (blue)
  - Multiple classes per day (stacked icons)
- Click day → Detail modal

**Statistics Panel:**
- Overall attendance rate: 92% (large circular progress)
- Breakdown by course (horizontal bar chart):
  - Lập trình Web: 95%
  - Cơ sở dữ liệu: 90%
  - AI: 88%
- Breakdown by status (pie chart):
  - Present: 46 (green)
  - Absent: 3 (red)
  - Late: 1 (yellow)

**Attendance Detail Table:**
- Columns: Ngày | Môn học | Trạng thái | Ghi chú
- Filterable by status
- Export CSV

---

## 8. TÀI LIỆU SCREEN

**Layout: Grid + List toggle**

**Header:**
- Title: "Tài liệu học tập"
- View toggle: Grid | List
- Filter: Môn học, Loại file (PDF, DOC, Video, Link)
- Search bar

**Grid View:**
- Cards (3-4 columns):
  - Each card:
    - File icon (based on type)
    - Thumbnail (if image/pdf)
    - File name
    - Course name (small, gray)
    - File size
    - Upload date
    - Download count
    - Actions: Download, Preview, Share
  - Hover: shadow-lg

**List View:**
- Table:
  - Columns: Icon | Tên file | Môn học | Loại | Kích thước | Ngày tải | Actions
  - Click row → Preview modal or download

**Preview Modal:**
- PDF viewer (if PDF)
- Image viewer (if image)
- Video player (if video)
- Download button
- Print button

---

## 9. THÔNG BÁO SCREEN

**Header:**
- Title: "Thông báo"
- Filters: Tất cả | Chưa đọc | Đã đọc
- Type filter: Hệ thống | Điểm | Lịch học | Thông báo chung
- Mark all as read button

**Notification List:**
- Cards (stacked):
  - Each notification:
    - Icon (based on type) + color
    - Title (bold if unread)
    - Content (full text or truncated)
    - Timestamp: "2 giờ trước"
    - Unread indicator (blue dot on left)
    - Actions: Mark read, Delete
  - Click → Expand or open detail
- Load more pagination

**Notification types:**
- 📊 Điểm: "Đã có điểm môn Lập trình Web"
- 📅 Lịch học: "Thay đổi phòng học môn AI"
- 🔔 Thông báo: "Mở đăng ký học phần HK2"
- ⚠️ Cảnh báo: "Sắp hết hạn đăng ký"

---

## 10. AI CHATBOT SCREEN

**Layout: Full screen or floating widget**

**Floating Widget (minimized):**
- Bottom right corner
- Circle button (64x64)
- AI icon + badge (unread)
- Click → Expand to full chat

**Full Chat Interface:**

**Header:**
- Title: "AI Assistant 🤖"
- Subtitle: "Trợ lý ảo hỗ trợ học tập"
- New chat button
- Minimize button
- Close button

**Left Sidebar (Chat History - collapsible):**
- List of previous sessions:
  - Auto-generated title
  - Timestamp
  - Preview first message
  - Delete button
- Click → Load session

**Main Chat Area:**
- Messages list (scrollable):
  - User messages:
    - Right-aligned
    - Blue background (#3B82F6)
    - White text
    - Rounded corners (rounded-2xl)
    - Max width 70%
  - AI messages:
    - Left-aligned
    - White background
    - Gray text
    - AI avatar (left)
    - Markdown support (bold, italic, lists, code)
    - Code blocks with syntax highlighting
    - Tables (responsive)
    - Source citations (collapsible chips):
      - "📄 Quy chế đào tạo.pdf (trang 15)"
      - Click → View source
    - Actions: Copy, Regenerate, Thumbs up/down
  - System messages:
    - Centered, italic, gray
- Auto-scroll to bottom
- Typing indicator: "AI đang trả lời..." (animated dots)

**Suggested Questions (when empty):**
- Chips (clickable):
  - "Quy chế đào tạo tín chỉ là gì?"
  - "Cách tính GPA như thế nào?"
  - "Điều kiện tốt nghiệp?"
  - "Lịch thi học kỳ 2024-1?"
  - "Học phí học kỳ này?"

**Input Area (sticky bottom):**
- Textarea:
  - Auto-resize (1-5 rows)
  - Placeholder: "Nhập câu hỏi của bạn..."
  - Markdown shortcuts hint
- Actions bar:
  - Voice input button (mic icon)
  - File upload button (paperclip icon)
  - Send button (arrow icon, blue)
- Character count (if approaching limit)

**Features:**
- Streaming response (text appears gradually)
- Copy message to clipboard
- Regenerate response
- Feedback (thumbs up/down)
- Voice input support
- Image upload (for questions about documents)

---

## 11. HỒ SƠ / PROFILE SCREEN

**Header:**
- Cover photo (gradient or upload)
- Avatar (large, center, overlap cover)
- Edit button (top right)

**Profile Info:**
- Full name (large)
- Student code
- Major + Faculty
- Admission year
- Status badge (Đang học - green)

**Tabs:**

Tab 1 - Thông tin cá nhân:
- Email
- Phone
- Date of birth
- Address
- Parent contact
- Edit button

Tab 2 - Học tập:
- GPA
- Credits completed
- Current semester
- Expected graduation

Tab 3 - Thành tích:
- Awards list
- Certificates
- Activity participation

**Settings:**
- Change password
- Notification preferences (toggles)
- Language (VN/EN)
- Theme (Light/Dark)

---

## DESIGN SPECIFICATIONS

**Typography:**
- Font family: Inter or Geist
- Headings: 
  - H1: 2.25rem (36px) font-bold
  - H2: 1.875rem (30px) font-semibold
  - H3: 1.5rem (24px) font-semibold
- Body: 1rem (16px) font-normal
- Small: 0.875rem (14px)

**Spacing:**
- Section gaps: gap-8
- Card padding: p-6
- Grid gaps: gap-6

**Shadows:**
- Cards: shadow-sm
- Hover: shadow-lg
- Modals: shadow-2xl

**Borders:**
- Radius: rounded-lg (8px)
- Cards: rounded-xl (12px)
- Buttons: rounded-md (6px)

**Animations:**
- Transitions: transition-all duration-300
- Hover: scale-105 or shadow increase
- Page transitions: Fade in/out
- Loading: Skeleton screens (Shadcn Skeleton)

**Accessibility:**
- WCAG 2.1 AA compliant
- Proper ARIA labels
- Keyboard navigation (Tab, Enter, Esc)
- Focus indicators (ring-2 ring-blue-500)
- Color contrast ratios > 4.5:1

**Responsive:**
- Mobile: Stack vertically, bottom nav, full-width cards
- Tablet: 2-column grids, icon sidebar
- Desktop: 3-4 column grids, full sidebar

---

## COMPONENTS TO USE (Shadcn UI)

- Card, CardHeader, CardTitle, CardContent
- Table, TableHeader, TableRow, TableCell
- Button (variants: default, outline, ghost, destructive)
- Badge (variants: default, secondary, outline)
- Dialog, DialogContent, DialogHeader, DialogTitle
- Dropdown Menu
- Select, SelectTrigger, SelectContent
- Input, Textarea
- Tabs, TabsList, TabsTrigger, TabsContent
- Progress
- Avatar, AvatarImage, AvatarFallback
- ScrollArea
- Skeleton (loading states)
- Toast (notifications)
- Calendar
- Popover
- Sheet (mobile drawer)

---

## SAMPLE DATA TO USE

**Student:**
- Name: Nguyễn Văn An
- Code: SV2021001
- Major: Công nghệ Thông tin
- Faculty: Khoa CNTT
- GPA: 3.45
- Credits: 98/120

**Courses (current semester):**
1. CS301 - Lập trình Web (3 TC, T2: 7-9, T4: 9-11, TS. Nguyễn Văn A, P.302-A3)
2. CS302 - Cơ sở dữ liệu (3 TC, T3: 13-15, T5: 13-15, PGS. Trần Thị B, P.401-B2)
3. CS303 - Trí tuệ nhân tạo (3 TC, T2: 13-15, T6: 7-9, TS. Lê Văn C, P.205-C1)
4. CS304 - Phát triển ứng dụng di động (3 TC, T4: 13-15, P.301-A2)
5. CS305 - An toàn thông tin (3 TC, T5: 7-9, P.102-B1)
6. EN201 - Tiếng Anh chuyên ngành (3 TC, T3: 9-11, P.501-D1)

---

## ADDITIONAL FEATURES

**Dark Mode:**
- Toggle in user menu
- Dark backgrounds: slate-900, slate-800
- Adjust text colors for contrast
- Smooth transition

**Loading States:**
- Skeleton screens for initial load
- Spinner for actions
- Progress bars for uploads
- Shimmer effect

**Empty States:**
- Friendly illustrations
- Helpful messages
- Call-to-action buttons

**Error States:**
- Clear error messages
- Retry buttons
- Contact support link

---

## EXPORT REQUIREMENTS

Please generate:
1. Complete React TypeScript components
2. Proper file structure (components/, pages/, lib/)
3. Tailwind CSS configuration
4. Shadcn UI component imports
5. Responsive design code
6. Dark mode implementation
7. Example data/mock data
8. Comments explaining key sections

Make it production-ready, beautiful, and user-friendly.
```

---

# 🎨 PROMPT CHO MIDJOURNEY (UI MOCKUPS)

## Copy từng prompt dưới đây (chạy riêng từng cái):

### 1. Dashboard Mockup:
```
modern student dashboard UI for university education system, clean interface, blue color scheme #3B82F6, 4 stats cards showing GPA credits attendance courses, schedule table, notification panel, sidebar navigation, professional design, figma style, light background, high quality, detailed, 8k --ar 16:9 --v 6
```

### 2. Schedule Calendar:
```
university student schedule calendar interface, weekly view, class time blocks in blue gradient, clean modern design, time slots 7am to 5pm, course names and rooms on blocks, today highlighted, minimalist style, figma mockup, white background --ar 16:9 --v 6
```

### 3. Grade Management:
```
student grades screen UI, large GPA display 3.45/4.0, grades table with scores, line chart showing GPA trend, blue and green color scheme, modern clean interface, data visualization, professional education portal design, figma style --ar 16:9 --v 6
```

### 4. Course Registration:
```
course registration interface, left sidebar cart with selected courses, main area with course cards grid, capacity progress bars, teacher avatars, blue primary color, modern university portal UI, clean design, figma mockup --ar 16:9 --v 6
```

### 5. AI Chatbot:
```
AI chatbot interface for education, chat bubbles, blue user messages right-aligned, white AI responses left-aligned, AI avatar, markdown text, source citations chips, modern messaging UI, clean design like ChatGPT, suggested questions chips at bottom --ar 9:16 --v 6
```

### 6. Mobile App (All screens):
```
mobile app UI for student portal, multiple screens including dashboard, schedule, grades, chat, bottom navigation, modern iOS style, blue accent color, clean interface, university education app, professional design, app mockup --ar 9:16 --v 6
```

### 7. Complete System Overview:
```
complete university student portal UI system, multiple screens, dashboard, calendar, grades, registration, chatbot, profile, modern web application design, blue color scheme, cohesive design system, professional education platform, figma presentation style --ar 16:9 --v 6
```

---

# 💬 PROMPT CHO CHATGPT-4 / CLAUDE

## Copy prompt này để generate từng màn hình:

```
I need you to create a complete UI design specification for a Student Portal in a University Education Management System.

**Context:**
- Target users: University students
- Purpose: Manage academic information, schedules, grades, course registration, and interact with AI chatbot
- Style: Modern, clean, professional
- Color scheme: Blue primary (#3B82F6), minimal, accessible

**Please provide detailed design specifications for these 10 screens:**

1. **Dashboard** - Overview with GPA stats, today's schedule, recent notifications
2. **Schedule** - Calendar view and list view of classes
3. **Grades** - GPA display, grades table, trend chart
4. **Course Registration** - Browse courses, add to cart, conflict detection
5. **Attendance** - Calendar with attendance status, statistics
6. **Materials** - Documents library with grid/list view
7. **Notifications** - Notification feed with filters
8. **AI Chatbot** - Full chat interface with history, markdown support, source citations
9. **Profile** - Student information and settings
10. **Mobile Version** - Responsive mobile adaptation

**For each screen, include:**
- Layout structure (header, sidebar, content areas)
- Component breakdown (cards, tables, buttons, etc.)
- Content specifications (what data to show)
- Interaction patterns (hover, click, animations)
- Responsive behavior
- Accessibility considerations

**Design System:**
- Typography: Inter font, heading sizes, body text
- Colors: Primary, secondary, semantic (success, warning, error)
- Spacing: 8px grid system
- Components: Based on modern design systems (Material Design / Shadcn UI style)
- Icons: Simple line icons (lucide-react style)

Please provide this as a comprehensive design specification document that a designer or developer can use to implement the UI.

Also include:
- Sample data for each screen
- User flow between screens
- Key features and interactions
- Best practices for educational portals

Make it detailed, professional, and ready for implementation.
```

---

# 📋 CHECKLIST

Sau khi generate, check xem đã có đủ chưa:

**Screens (10):**
- [ ] Dashboard
- [ ] Lịch học
- [ ] Điểm số
- [ ] Đăng ký học phần
- [ ] Điểm danh
- [ ] Tài liệu
- [ ] Thông báo
- [ ] AI Chatbot
- [ ] Hồ sơ
- [ ] Mobile version

**Components:**
- [ ] Sidebar navigation
- [ ] Stats cards
- [ ] Tables
- [ ] Charts
- [ ] Forms
- [ ] Modals
- [ ] Cards
- [ ] Buttons
- [ ] Badges

**Features:**
- [ ] Responsive design
- [ ] Dark mode
- [ ] Loading states
- [ ] Empty states
- [ ] Error handling
- [ ] Animations
- [ ] Accessibility

---

# 🎯 QUICK START

**Muốn thiết kế nhanh nhất?**

1. **Copy PROMPT CHO V0.DEV** (phần đầu tiên)
2. Vào https://v0.dev
3. Paste vào
4. Click "Generate"
5. Đợi 30-60 giây
6. Xem 3 design variations
7. Chọn cái đẹp nhất
8. Click "Code" để xem code (nếu cần)
9. Click "Share" để lưu link

**Done! Bạn có thiết kế đầy đủ UI rồi! 🎉**

---

# 📱 OUTPUT MẪU

Sau khi generate bạn sẽ có:

**Với v0.dev:**
- ✅ Preview trực tiếp các màn hình
- ✅ React + TypeScript code
- ✅ Tailwind CSS styling
- ✅ Shadcn UI components
- ✅ Responsive design
- ✅ Có thể edit và regenerate

**Với Midjourney:**
- ✅ 4 mockup designs đẹp
- ✅ High quality images (8K)
- ✅ Có thể upscale
- ✅ Download PNG
- ✅ Use làm reference

**Với ChatGPT/Claude:**
- ✅ Chi tiết design specs
- ✅ Component breakdown
- ✅ Layout explanations
- ✅ Code snippets (nếu yêu cầu)
- ✅ Best practices

---

**🚀 Chúc bạn có được thiết kế đẹp! Copy và paste ngay nhé!**

**Cập nhật:** 03/11/2025

