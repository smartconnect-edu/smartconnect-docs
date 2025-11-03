# HƯỚNG DẪN IMPORT VÀO NOTION

## Tài liệu Quản lý Đồ án Tốt nghiệp

---

## 📋 MỤC LỤC

1. [Giới thiệu](#giới-thiệu)
2. [Chuẩn bị](#chuẩn-bị)
3. [Import Markdown vào Notion](#import-markdown-vào-notion)
4. [Tổ chức tài liệu trong Notion](#tổ-chức-tài-liệu-trong-notion)
5. [Hiển thị Diagrams trong Notion](#hiển-thị-diagrams-trong-notion)
6. [Tips & Tricks](#tips--tricks)

---

## 🎯 GIỚI THIỆU

Tài liệu này hướng dẫn cách import các file Markdown (PROJECT_SCOPE, SRS, WBS, ROADMAP) vào Notion để quản lý đồ án chuyên nghiệp.

### Tại sao sử dụng Notion?

✅ **Trực quan:** Giao diện đẹp, dễ đọc  
✅ **Tổ chức tốt:** Database, kanban, timeline  
✅ **Collaboration:** Chia sẻ với giảng viên, bạn bè  
✅ **Sync:** Đồng bộ đa thiết bị  
✅ **Export:** Xuất PDF để nộp báo cáo  

---

## 🛠️ CHUẨN BỊ

### 1. Tạo tài khoản Notion (miễn phí)
- Truy cập: https://www.notion.so
- Đăng ký bằng email hoặc Google
- Tạo Workspace mới cho đồ án

### 2. Chuẩn bị files
Các file trong thư mục `docs/`:
- `PROJECT_SCOPE.md`
- `SRS.md`
- `WBS.md`
- `ROADMAP.md`
- `USE_CASE_SPECIFICATION.md`
- `SRS_SIMPLE.md`

---

## 📥 IMPORT MARKDOWN VÀO NOTION

### Phương pháp 1: Import trực tiếp file Markdown

#### Bước 1: Tạo Page mới
1. Click **New page** trong Notion
2. Đặt tên: "Đồ án Tốt nghiệp - [Tên dự án]"

#### Bước 2: Import file
1. Click vào menu `⋮⋮` (góc trên bên phải)
2. Chọn **Import**
3. Chọn **Markdown**
4. Chọn file `.md` từ thư mục `docs/`
5. Click **Import**

#### Bước 3: Lặp lại cho các file khác
Import lần lượt:
- `PROJECT_SCOPE.md` → Tạo page "📋 Project Scope"
- `SRS.md` → Tạo page "📄 SRS - Đặc tả Yêu cầu"
- `WBS.md` → Tạo page "🗂️ WBS - Phân rã Công việc"
- `ROADMAP.md` → Tạo page "🗺️ Roadmap - Lộ trình"

### Phương pháp 2: Copy & Paste

1. Mở file `.md` trong VS Code hoặc text editor
2. Copy toàn bộ nội dung (Ctrl+A, Ctrl+C)
3. Tạo page mới trong Notion
4. Paste nội dung (Ctrl+V)
5. Notion tự động format Markdown

---

## 🗂️ TỔ CHỨC TÀI LIỆU TRONG NOTION

### Cấu trúc đề xuất

```
📚 Đồ án Tốt nghiệp
├── 📋 Tổng quan
│   ├── Thông tin cơ bản
│   ├── Mục tiêu
│   └── Timeline
│
├── 📁 Tài liệu Dự án
│   ├── 📄 Project Scope
│   ├── 📄 SRS (Đặc tả Yêu cầu)
│   ├── 📄 SRS Simple
│   ├── 🗂️ WBS
│   ├── 🗺️ Roadmap
│   └── 📋 Use Case
│
├── 💻 Thiết kế & Phát triển
│   ├── Kiến trúc hệ thống
│   ├── Database Design (ERD)
│   ├── API Design
│   └── UI/UX Design
│
├── ✅ Quản lý Công việc
│   ├── 📊 Kanban Board
│   ├── ⏱️ Timeline
│   └── ✅ Checklist
│
└── 📝 Báo cáo & Presentation
    ├── Báo cáo đồ án
    ├── Slides
    └── Video Demo
```

### Tạo Dashboard

#### Bước 1: Tạo page chính
```
Tạo page mới: "📚 Đồ án Tốt nghiệp"
```

#### Bước 2: Thêm các blocks
- **Callout:** Thông tin quan trọng
- **Table of Contents:** Mục lục tự động
- **Heading:** Tiêu đề các phần
- **Page Link:** Link đến các tài liệu

#### Ví dụ Dashboard:

```markdown
# 📚 Đồ án Tốt nghiệp - Hệ thống Quản lý Đào tạo

> 💡 **Thông tin dự án**
> - Sinh viên: [Họ tên]
> - MSSV: [Mã số]
> - Giảng viên: [Tên GVHD]
> - Thời gian: 12 tuần (11/2025 - 01/2026)

## 📅 Timeline
[Embed Gantt chart or Timeline database]

## 📁 Tài liệu
- [📄 Project Scope](/project-scope)
- [📄 SRS](/srs)
- [🗂️ WBS](/wbs)
- [🗺️ Roadmap](/roadmap)

## ✅ Tiến độ
[To-do list hoặc Progress bar]

## 📊 Statistics
- Tuần hiện tại: 4/12
- Hoàn thành: 35%
- Tasks: 15/45
```

---

## 🎨 HIỂN THỊ DIAGRAMS TRONG NOTION

### ⚠️ Lưu ý quan trọng

**Notion KHÔNG hỗ trợ render Mermaid diagrams trực tiếp!**

### Giải pháp

#### 1. Chuyển Mermaid thành hình ảnh

**Công cụ online:**
- **Mermaid Live Editor:** https://mermaid.live
- **Kroki:** https://kroki.io

**Các bước:**
1. Mở Mermaid Live Editor
2. Copy code Mermaid từ file MD
3. Paste vào editor
4. Click **Download PNG/SVG**
5. Upload ảnh vào Notion

**Ví dụ:**
```mermaid
gantt
    title Lịch trình Dự án
    dateFormat YYYY-MM-DD
    
    section Giai đoạn 1
    Phân tích yêu cầu :a1, 2025-11-03, 2w
    Thiết kế hệ thống :a2, 2025-11-17, 2w
```
→ Copy code này vào https://mermaid.live → Download PNG → Upload vào Notion

#### 2. Sử dụng Embed (Nâng cao)

**Embed Mermaid Chart:**
1. Tạo diagram tại: https://mermaid.ink/
2. Copy URL
3. Trong Notion: Type `/embed` → Paste URL

**Hoặc embed từ các tools:**
- **Lucidchart:** https://lucidchart.com
- **Draw.io:** https://app.diagrams.net
- **Excalidraw:** https://excalidraw.com

#### 3. Giữ nguyên code (không render)

Nếu muốn giữ code Mermaid để tham khảo:
1. Tạo **Code block** trong Notion
2. Chọn language: `mermaid`
3. Paste code
4. Thêm caption: "Xem diagram tại [link]"

---

## 🎯 TIPS & TRICKS

### 1. Toggle Lists cho nội dung dài
Sử dụng **Toggle** để ẩn/hiện nội dung:
```
> Toggle: Danh sách Use Cases (15 items)
  - UC-01: Đăng nhập
  - UC-02: Xem điểm
  ...
```

### 2. Database cho WBS
Chuyển WBS thành **Table Database:**

| ID | Task | Duration | Owner | Status |
|----|------|----------|-------|--------|
| 1.1.1 | Phân tích yêu cầu | 2w | BA | ✅ Done |
| 1.1.2 | Thiết kế DB | 1w | Dev | 🔄 In Progress |

### 3. Gantt Chart bằng Timeline View
1. Tạo Database
2. Add properties:
   - **Task:** Text
   - **Start:** Date
   - **End:** Date
   - **Status:** Select
3. Chọn view: **Timeline**

### 4. Checklist cho Acceptance Criteria
```markdown
## ✅ Acceptance Criteria
- [ ] Đăng nhập thành công với thông tin đúng
- [ ] Thông báo lỗi khi sai mật khẩu
- [ ] Khóa tài khoản sau 5 lần nhập sai
```

### 5. Callout cho thông tin quan trọng
```markdown
> 💡 **Lưu ý:** AI Chatbot yêu cầu API key từ OpenAI
> 
> ⚠️ **Rủi ro:** Thiếu dataset cho training
>
> ✅ **Hoàn thành:** Module authentication đã done
```

### 6. Synced Blocks
- Tạo block ở một nơi
- Sync đến nhiều pages
- Cập nhật 1 lần, áp dụng mọi nơi

### 7. Backlinks
- Mention page: `@Page name`
- Tạo liên kết giữa các tài liệu
- Dễ navigation

### 8. Templates
Tạo template cho:
- Weekly progress report
- Meeting notes
- Testing checklist

---

## 📤 EXPORT TỪ NOTION

### Export PDF (để nộp báo cáo)

1. Mở page cần export
2. Click `⋮⋮` → **Export**
3. Chọn **PDF**
4. Chọn options:
   - ✅ Include subpages
   - ✅ Include comments
   - Chọn page size: A4
5. Click **Export**

### Export Markdown (backup)

1. Click `⋮⋮` → **Export**
2. Chọn **Markdown & CSV**
3. ✅ Include subpages
4. Click **Export**
5. Giải nén file ZIP

---

## 🎨 MẪU NOTION TEMPLATE

### Template 1: Dashboard Tổng quan

```
┌─────────────────────────────────────────────────┐
│  📚 Đồ án Tốt nghiệp                             │
│  Hệ thống Quản lý Đào tạo với AI Chatbot        │
└─────────────────────────────────────────────────┘

┌─ 📊 Tổng quan ─────────────────────────────────┐
│ Tuần hiện tại: 4/12                             │
│ Progress: ████████░░░░░░░░░░ 35%               │
│ Tasks hoàn thành: 15/45                         │
└─────────────────────────────────────────────────┘

┌─ 📅 Timeline ──────────────────────────────────┐
│ [Gantt chart hoặc Timeline view]                │
└─────────────────────────────────────────────────┘

┌─ 📁 Tài liệu ──────────────────────────────────┐
│ • Project Scope                                 │
│ • SRS                                           │
│ • WBS                                           │
│ • Roadmap                                       │
└─────────────────────────────────────────────────┘

┌─ ✅ Task tuần này ─────────────────────────────┐
│ [ ] Hoàn thành module authentication           │
│ [ ] Thiết kế ERD                                │
│ [ ] Nghiên cứu RAG architecture                 │
└─────────────────────────────────────────────────┘
```

### Template 2: WBS Database

**Table view:**
```
ID   | Task              | Duration | Owner | Status      | Priority
-----|-------------------|----------|-------|-------------|----------
1.1  | Phân tích         | 2w       | BA    | Done        | High
1.2  | Thiết kế          | 2w       | Dev   | In Progress | High
2.1  | Backend API       | 2w       | Dev   | Todo        | Medium
```

**Kanban view:**
```
┌─ To Do ────┐  ┌─ In Progress ─┐  ┌─ Done ──────┐
│ • Task 1   │  │ • Task 4      │  │ • Task 7    │
│ • Task 2   │  │ • Task 5      │  │ • Task 8    │
│ • Task 3   │  │ • Task 6      │  │ • Task 9    │
└────────────┘  └───────────────┘  └─────────────┘
```

---

## 🔗 TÀI LIỆU THAM KHẢO

### Notion Resources
- **Notion Help Center:** https://www.notion.so/help
- **Notion Templates:** https://www.notion.so/templates
- **Notion Community:** https://www.notion.so/community

### Mermaid Diagram Tools
- **Mermaid Live Editor:** https://mermaid.live
- **Mermaid Docs:** https://mermaid.js.org
- **Kroki:** https://kroki.io

### Diagram Tools (alternatives)
- **Lucidchart:** https://lucidchart.com
- **Draw.io:** https://app.diagrams.net
- **Excalidraw:** https://excalidraw.com
- **PlantUML:** https://plantuml.com

---

## 💡 KHUYẾN NGHỊ

### Nên làm:
✅ Import từng file riêng biệt để dễ quản lý  
✅ Sử dụng emoji icon cho mỗi page  
✅ Tạo Table of Contents cho navigation  
✅ Chuyển Mermaid diagrams thành hình ảnh  
✅ Sử dụng Database cho WBS và tasks  
✅ Export PDF thường xuyên để backup  

### Không nên:
❌ Import tất cả vào 1 page (quá dài, khó đọc)  
❌ Để nguyên Mermaid code (Notion không render)  
❌ Quên thêm metadata (tác giả, ngày, version)  
❌ Không tổ chức cấu trúc folder  

---

## 📞 HỖ TRỢ

Nếu gặp vấn đề khi import hoặc sử dụng Notion:
1. Xem Notion Help: https://www.notion.so/help
2. Tìm trên YouTube: "How to use Notion for thesis"
3. Hỏi ChatGPT hoặc Gemini

---

**Chúc bạn thành công với đồ án! 🎓**

---

**Version:** 1.0  
**Ngày:** 03/11/2025  
**Tác giả:** AI Assistant

