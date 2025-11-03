# 📚 TÀI LIỆU DỰ ÁN

## Hệ thống Quản lý Đào tạo với AI Chatbot RAG

---

## 📋 DANH MỤC TÀI LIỆU

### 1. **PROJECT_SCOPE.md** 📋
Tài liệu phạm vi dự án, xác định rõ các chức năng trong/ngoài phạm vi.

**Nội dung chính:**
- Mục tiêu dự án
- Phạm vi (In/Out scope)
- Mind map tổng quan
- Timeline Gantt chart
- Các giới hạn kỹ thuật
- Rủi ro và giải pháp

**Diagrams:**
- ✅ Mindmap: Tổng quan phạm vi
- ✅ Gantt Chart: Lịch trình 12 tuần

---

### 2. **SRS.md** 📄
Đặc tả yêu cầu phần mềm (Software Requirements Specification) chi tiết.

**Nội dung chính:**
- Yêu cầu chức năng (FR)
- Yêu cầu phi chức năng (NFR)
- Use Cases
- Kiến trúc hệ thống
- Database Design (ERD)
- Yêu cầu giao diện

**Diagrams:**
- ✅ Architecture Diagram: Kiến trúc hệ thống
- ✅ ERD: Thiết kế cơ sở dữ liệu
- ✅ Component Diagram: Các thành phần

---

### 3. **SRS_SIMPLE.md** 📝
Phiên bản rút gọn của SRS, dễ đọc hơn cho người không chuyên.

**Nội dung chính:**
- Tóm tắt chức năng chính
- Use Cases đơn giản
- Yêu cầu cơ bản

---

### 4. **WBS.md** 🗂️
Cấu trúc phân rã công việc (Work Breakdown Structure).

**Nội dung chính:**
- Phân rã công việc theo cấp độ
- Thời lượng từng task
- Phân công trách nhiệm
- Phụ thuộc giữa các task
- Resource allocation

**Diagrams:**
- ✅ WBS Tree: Cây phân rã công việc
- ✅ Flowchart: Quy trình làm việc

---

### 5. **ROADMAP.md** 🗺️
Lộ trình phát triển dự án 12 tuần.

**Nội dung chính:**
- 7 Milestones chính
- Chi tiết từng tuần
- Gantt chart
- Timeline diagram
- Flowchart quy trình
- Kế hoạch phát triển tính năng
- Rủi ro và giải pháp
- Tiêu chí thành công

**Diagrams:**
- ✅ Gantt Chart: Lịch trình chi tiết
- ✅ Flowchart: Quy trình thực hiện
- ✅ Timeline: Các mốc quan trọng

---

### 6. **USE_CASE_SPECIFICATION.md** 📊
Đặc tả Use Case chi tiết cho từng chức năng.

**Nội dung chính:**
- Use Case Diagram
- Đặc tả chi tiết từng UC
- Flow of Events
- Pre/Post conditions
- Alternative flows

---

### 7. **NOTION_GUIDE.md** 🎨
Hướng dẫn import tài liệu vào Notion.

**Nội dung chính:**
- Cách import Markdown vào Notion
- Tổ chức tài liệu trong Notion
- Hiển thị Mermaid diagrams
- Templates và tips
- Export PDF từ Notion

---

## 🎯 CÁC SƠ ĐỒ MERMAID

Tất cả các file đều có **Mermaid diagrams** để trực quan hóa:

### Roadmap (ROADMAP.md)
```mermaid
- Gantt Chart (timeline 12 tuần)
- Flowchart (quy trình dự án)
- Timeline (các mốc quan trọng)
```

### SRS (SRS.md)
```mermaid
- Architecture Diagram (kiến trúc hệ thống)
- ERD (database design)
```

### WBS (WBS.md)
```mermaid
- Tree Diagram (cây phân rã công việc)
```

### Project Scope (PROJECT_SCOPE.md)
```mermaid
- Mindmap (tổng quan phạm vi)
- Gantt Chart (lịch trình)
```

---

## 📖 HƯỚNG DẪN SỬ DỤNG

### Đọc trên GitHub
Tất cả file `.md` đều hỗ trợ Mermaid diagrams trên GitHub.

**Cách xem:**
1. Upload lên GitHub repository
2. Mở file trực tiếp trên GitHub
3. Diagrams tự động render

### Đọc trên VS Code
Cài extension: **Markdown Preview Mermaid Support**

**Cách cài:**
1. Mở VS Code
2. Extensions → Search "Markdown Preview Mermaid"
3. Install extension
4. Preview (Ctrl+Shift+V)

### Import vào Notion
Xem file **NOTION_GUIDE.md** để biết chi tiết.

**Tóm tắt:**
1. Import file `.md` vào Notion
2. Chuyển Mermaid code thành hình ảnh (dùng https://mermaid.live)
3. Tổ chức theo cấu trúc folder
4. Export PDF khi cần

---

## 🚀 LỘ TRÌNH DỰ ÁN (TÓM TẮT)

```
Tuần 1-2:  Phân tích yêu cầu
Tuần 3-4:  Thiết kế hệ thống
Tuần 5-6:  Phát triển Backend & Frontend
Tuần 7-8:  Phát triển AI Chatbot RAG
Tuần 9-10: Kiểm thử và sửa lỗi
Tuần 11:   Triển khai và tài liệu
Tuần 12:   Hoàn thiện báo cáo, slides, demo
```

---

## 🛠️ CÔNG NGHỆ SỬ DỤNG

### Backend
- Python 3.10+ / FastAPI / Django
- PostgreSQL
- Redis

### Frontend
- React.js / Vue.js
- Material-UI / Ant Design

### AI Chatbot RAG
- LangChain / LlamaIndex
- Vector DB: ChromaDB / Pinecone
- LLM: OpenAI GPT-4 / Google Gemini

### DevOps
- Docker
- Git, GitHub

---

## 📊 TIẾN ĐỘ DỰ ÁN

| Giai đoạn | Tuần | Trạng thái |
|-----------|------|------------|
| Phân tích yêu cầu | 1-2 | ✅ Hoàn thành |
| Thiết kế hệ thống | 3-4 | 🔄 Đang thực hiện |
| Phát triển Backend | 5-6 | ⏳ Chưa bắt đầu |
| AI Chatbot RAG | 7-8 | ⏳ Chưa bắt đầu |
| Kiểm thử | 9-10 | ⏳ Chưa bắt đầu |
| Triển khai | 11 | ⏳ Chưa bắt đầu |
| Hoàn thiện báo cáo | 12 | ⏳ Chưa bắt đầu |

---

## 📝 CHECKLIST

### Tài liệu
- [x] PROJECT_SCOPE.md
- [x] SRS.md
- [x] SRS_SIMPLE.md
- [x] WBS.md
- [x] ROADMAP.md
- [x] USE_CASE_SPECIFICATION.md
- [x] NOTION_GUIDE.md

### Diagrams
- [x] Gantt Charts
- [x] Flowcharts
- [x] ERD
- [x] Architecture Diagram
- [x] WBS Tree
- [x] Mindmap
- [x] Timeline

### Phát triển
- [ ] Setup project
- [ ] Database design
- [ ] Backend APIs
- [ ] Frontend UI
- [ ] AI Chatbot RAG
- [ ] Integration
- [ ] Testing
- [ ] Deployment

---

## 🎓 GHI CHÚ

### Quan trọng
- ⚠️ Cập nhật tiến độ hàng tuần
- ⚠️ Backup tài liệu thường xuyên
- ⚠️ Commit code đều đặn
- ⚠️ Kiểm thử liên tục

### Tham khảo
- Xem **ROADMAP.md** để biết chi tiết lịch trình
- Xem **SRS.md** để hiểu yêu cầu chức năng
- Xem **WBS.md** để theo dõi công việc
- Xem **NOTION_GUIDE.md** để quản lý trên Notion

---

## 📞 LIÊN HỆ

- **Sinh viên:** [Họ tên]
- **MSSV:** [Mã số]
- **Giảng viên hướng dẫn:** [Tên GVHD]
- **Email:** [Email]
- **GitHub:** [Link repo]

---

## 📄 LICENSE

© 2025 - Đồ án Tốt nghiệp

---

**Cập nhật lần cuối:** 03/11/2025  
**Version:** 1.0

