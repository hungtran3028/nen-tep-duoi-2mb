# Nén Tệp Luôn Dưới 2MB (Web Tool)

Công cụ nén tệp chạy **100% trên trình duyệt** (không tải tệp lên bất kỳ máy chủ nào), giúp nén tệp xuống **dưới 2 MB** (hoặc dung lượng tùy chỉnh) chỉ với 1 click.

## Tính năng chính
- **Bảo mật tuyệt đối**: Toàn bộ quá trình xử lý diễn ra ngay trên thiết bị người dùng.
- **Ảnh (`JPG`, `PNG`, `WebP`, `BMP`, `GIF`)**: Tự tìm chất lượng & kích thước tối ưu qua HTML5 Canvas (giữ nền trong suốt khi cần).
- **PDF (`.pdf`)**: Nén thông minh từng trang bằng `pdf.js` + `jsPDF` (giữ đúng kích thước và hướng trang).
- **Office (`.docx`, `.xlsx`, `.pptx`)**: Nén ảnh nhúng & tệp nhúng bên trong bằng `JSZip`, giữ nguyên cấu trúc XML.
- **ZIP & tệp khác**: Nén sâu `DEFLATE` mức 9, hỗ trợ tùy chọn **chia nhỏ thành `.part001`, `.part002`...** đều dưới giới hạn.
- **Tải hàng loạt**: Chọn nhiều tệp cùng lúc, tải lẻ hoặc tải tất cả dạng `.zip`.
- **Dùng được cả máy tính và điện thoại**, không cần cài phần mềm.

## Ghép lại tệp khi dùng chế độ chia nhỏ
- **Windows (CMD):**
  ```bat
  copy /b ten_tep.part* ten_tep
  ```
- **macOS / Linux:**
  ```bash
  cat ten_tep.part* > ten_tep
  ```
