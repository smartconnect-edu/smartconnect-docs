# ⚡ QUICK START GUIDE

## Hướng dẫn Nhanh - Xem và Sử dụng Tài liệu Dự án

---

## 🎯 MỤC ĐÍCH

Hướng dẫn nhanh để bắt đầu xem và sử dụng tài liệu dự án một cách hiệu quả nhất.

---

## 📖 XEM TÀI LIỆU

### Option 1: Xem trên GitHub (Khuyên dùng)

**Ưu điểm:**
- ✅ Render Mermaid diagrams tự động
- ✅ Giao diện đẹp, chuyên nghiệp
- ✅ Dễ share link

**Cách làm:**
1. Upload thư mục `docs/` lên GitHub repo
2. Mở file `.md` trực tiếp trên GitHub
3. Tất cả diagrams tự động hiển thị

### Option 2: Xem trên VS Code

**Yêu cầu:**
- VS Code
- Extension: **Markdown Preview Mermaid Support**

**Cách làm:**
1. Mở VS Code
2. Install extension: `Markdown Preview Mermaid Support`
3. Mở file `.md`
4. Nhấn `Ctrl+Shift+V` để preview

### Option 3: Import vào Notion

**Phù hợp cho:**
- Quản lý dự án
- Collaboration
- Export PDF

**Cách làm:**
- Xem chi tiết tại: **NOTION_GUIDE.md**

---

## 📁 THỨ TỰ ĐỌC TÀI LIỆU

### Lần đầu tiên? Đọc theo thứ tự này:

```
1️⃣ README.md          (Tổng quan toàn bộ tài liệu)
     ↓
2️⃣ PROJECT_SCOPE.md   (Phạm vi dự án, mục tiêu)
     ↓
3️⃣ ROADMAP.md         (Lộ trình 12 tuần)
     ↓
4️⃣ SRS_SIMPLE.md      (Yêu cầu đơn giản)
     ↓
5️⃣ SRS.md             (Yêu cầu chi tiết)
     ↓
6️⃣ WBS.md             (Phân rã công việc)
     ↓
7️⃣ USE_CASE_SPECIFICATION.md (Chi tiết Use Cases)
```

### Đã hiểu rồi? Tham khảo theo mục đích:

**Muốn biết lịch trình?**
→ `ROADMAP.md`

**Muốn biết chức năng?**
→ `SRS.md` hoặc `SRS_SIMPLE.md`

**Muốn biết công việc cụ thể?**
→ `WBS.md`

**Muốn import vào Notion?**
→ `NOTION_GUIDE.md`

---

## 🎨 XEM DIAGRAMS

### Mermaid Diagrams trong tài liệu

Tất cả file đều có diagrams:

| File | Diagrams |
|------|----------|
| ROADMAP.md | Gantt Chart, Flowchart, Timeline |
| SRS.md | Architecture, ERD |
| WBS.md | Tree Diagram |
| PROJECT_SCOPE.md | Mindmap, Gantt Chart |

### Cách xem diagrams

#### Trên GitHub:
- Tự động render ✅

#### Trên VS Code:
- Cài extension: `Markdown Preview Mermaid Support`
- Preview: `Ctrl+Shift+V`

#### Trên Notion:
- Chuyển thành hình ảnh
- Dùng: https://mermaid.live
- Copy code → Download PNG → Upload

#### Trên các editor khác:
- Dùng online editor: https://mermaid.live
- Copy code Mermaid
- Xem diagram

---

## 🚀 BẮT ĐẦU DỰ ÁN

### Tuần 1-2: Phân tích Yêu cầu

**Đọc:**
- PROJECT_SCOPE.md
- SRS_SIMPLE.md
- SRS.md

**Làm:**
- [ ] Hiểu rõ mục tiêu dự án
- [ ] Xác định các chức năng chính
- [ ] Vẽ Use Case Diagram
- [ ] Viết đặc tả Use Cases

**Output:**
- Tài liệu SRS hoàn chỉnh
- Use Case Diagram
- Use Case Specifications

### Tuần 3-4: Thiết kế Hệ thống

**Đọc:**
- SRS.md (phần Architecture & ERD)
- ROADMAP.md (phần công nghệ)

**Làm:**
- [ ] Thiết kế kiến trúc tổng thể
- [ ] Thiết kế Database (ERD)
- [ ] Thiết kế API
- [ ] Thiết kế UI/UX

**Output:**
- Architecture Diagram
- ERD
- API Documentation
- UI/UX Mockups

### Tuần 5-12: Phát triển & Hoàn thiện

**Đọc:**
- WBS.md (công việc chi tiết)
- ROADMAP.md (lộ trình từng tuần)

**Làm:**
- Theo dõi WBS để biết công việc cụ thể
- Check ROADMAP để theo timeline
- Update tiến độ thường xuyên

---

## ✅ CHECKLIST HÀNG TUẦN

### Đầu tuần
- [ ] Đọc ROADMAP.md - phần công việc tuần này
- [ ] Đọc WBS.md - danh sách tasks
- [ ] Lập kế hoạch tuần

### Giữa tuần
- [ ] Thực hiện tasks theo WBS
- [ ] Update tiến độ
- [ ] Ghi chú vấn đề gặp phải

### Cuối tuần
- [ ] Review công việc đã làm
- [ ] Cập nhật tài liệu nếu cần
- [ ] Chuẩn bị cho tuần sau

---

## 💡 TIPS

### Quản lý Tài liệu

✅ **Sao lưu thường xuyên**
- Commit lên GitHub hàng ngày
- Backup local

✅ **Cập nhật kịp thời**
- Có thay đổi → cập nhật ngay
- Ghi rõ version và ngày

✅ **Sử dụng Notion**
- Import tài liệu vào Notion
- Tạo Dashboard theo dõi tiến độ
- Export PDF khi cần

### Xem Diagrams

✅ **GitHub Desktop + VS Code**
- Edit code trong VS Code
- Preview Mermaid diagrams
- Commit lên GitHub
- Review final trên GitHub

✅ **Mermaid Live Editor**
- Test diagrams: https://mermaid.live
- Copy code → Paste → Preview
- Download PNG nếu cần

### Làm việc Hiệu quả

✅ **Ưu tiên công việc**
- Làm theo ROADMAP
- High priority trước
- Critical path đầu tiên

✅ **Theo dõi Tiến độ**
- Update WBS hàng tuần
- Check milestone
- Báo cáo GVHD định kỳ

---

## 🔧 TOOLS KHUYÊN DÙNG

### Code & Documentation
- **VS Code:** Edit Markdown, code
- **GitHub Desktop:** Git management
- **Notion:** Project management

### Diagrams
- **Mermaid Live:** https://mermaid.live
- **Draw.io:** https://app.diagrams.net
- **Excalidraw:** https://excalidraw.com

### Design
- **Figma:** UI/UX design
- **Canva:** Slides, presentation

### AI Tools
- **ChatGPT:** Code help, debugging
- **GitHub Copilot:** Code completion
- **Cursor:** AI code editor

---

## ⚠️ LƯU Ý

### Không nên
❌ Bỏ qua đọc tài liệu  
❌ Làm không theo lộ trình  
❌ Không backup code  
❌ Không commit thường xuyên  
❌ Không update tài liệu khi có thay đổi  

### Nên làm
✅ Đọc kỹ tài liệu trước khi bắt đầu  
✅ Theo ROADMAP chặt chẽ  
✅ Backup và commit code hàng ngày  
✅ Update tiến độ hàng tuần  
✅ Hỏi GVHD khi gặp khó khăn  

---

## 📞 CẦN GIÚP ĐỠ?

### Về tài liệu
- Xem **README.md** - Tổng quan
- Xem **NOTION_GUIDE.md** - Import Notion

### Về kỹ thuật
- Tham khảo **SRS.md** - Yêu cầu kỹ thuật
- Tham khảo **ROADMAP.md** - Công nghệ sử dụng

### Về tiến độ
- Check **ROADMAP.md** - Lộ trình
- Check **WBS.md** - Công việc chi tiết

---

## 🎯 MỤC TIÊU

```
📅 12 tuần
🎓 Hoàn thành đồ án tốt nghiệp
🚀 Hệ thống hoạt động tốt
📊 Tài liệu đầy đủ chuyên nghiệp
✅ Bảo vệ thành công
```

---

**Chúc bạn thành công! 🎉**

---

**Version:** 1.0  
**Ngày:** 03/11/2025

