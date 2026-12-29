# MASTER_PROMPT_REPORT.md — PHASE 2: ACADEMIC REPORT GENERATION

> Tệp này lưu lại yêu cầu tạo báo cáo học thuật Microsoft Word (`.docx`) cho bài thực hành học phần **Trực quan hóa dữ liệu với Python** (Giai đoạn 2).

## 1. Thông tin sinh viên và đề tài
- **Sinh viên:** Lê Hoàng Duy Minh
- **MSSV:** `079206005727` (`MSSV = 206005727`, `K = 7`, `frac = 0.87`, `random_state = 206005727`)
- **Học phần:** Trực quan hóa dữ liệu với Python
- **Tên báo cáo:** TRỰC QUAN HÓA DỮ LIỆU NĂNG LƯỢNG TOÀN CẦU BẰNG PYTHON
- **Ngôn ngữ báo cáo:** Tiếng Việt (chuẩn văn phong học thuật đại học)
- **Tệp đầu ra chính:** `report/BaoCao_TieuLuan_206005727.docx`

## 2. Yêu cầu kiểm tra nguồn dữ liệu bắt buộc
- Đối chiếu với `Huong_Dan_Lam_Bai_Sinh_Vien.docx` (nếu có), `owid-energy-data.csv`, `BaiThucHanh_206005727.ipynb`, `figures/`, `AI_USAGE.md`, `PROMPTING_LOG.md` (nếu có), `MASTER_PROMPT.md` (nếu có), `README.md`.
- Không bịa đặt số liệu, trích dẫn, biểu đồ hoặc kết quả thực thi.
- Không sửa đổi tệp CSV gốc hay tài liệu hướng dẫn của giảng viên.
- Mọi giá trị số trong báo cáo phải khớp hoàn toàn với kết quả thực thi từ notebook.

## 3. Tiêu chuẩn định dạng Microsoft Word
- **Khổ giấy:** A4, hướng dọc (Portrait), nền trắng.
- **Lề trang:** Trái 3 cm, Phải 2 cm, Trên 2 cm, Dưới 2 cm.
- **Phông chữ:** Times New Roman xuyên suốt toàn bộ tài liệu.
- **Cỡ chữ:** Văn bản chính 14 pt (Regular), Tên chương 16 pt (Bold, chữ hoa), Mục cấp 2 16 pt (Bold), Mục cấp 3 14 pt (Bold), Nội dung bảng 14 pt (Regular), Chú thích bảng 14 pt (Bold, đặt phía trên bảng), Chú thích hình 14 pt (Italic, đặt phía dưới hình), Tài liệu tham khảo và số trang 14 pt (Regular).
- **Đoạn văn:** Căn đều hai bên (Justified), giãn dòng 1.5, thụt đầu dòng 1.27 cm, khoảng cách sau đoạn 6 pt.
- **Trang bìa:** Trang đầu tiên hoàn toàn trống (không chữ, không viền, không số trang, không header/footer), có ngắt phân vùng (`Section Break - Next Page`) ngay sau trang bìa.
- **Đánh số trang:** Số Ả Rập bắt đầu từ trang 1 ngay sau trang bìa, đặt giữa phía dưới trang bằng trường tự động `PAGE`.
- **Mục lục tự động:** Dùng trường `TOC` dựa trên Heading 1, 2, 3; kèm Danh mục hình ảnh, Danh mục bảng biểu và Danh mục từ viết tắt.

## 4. Cấu trúc báo cáo bắt buộc
- Trang bìa (trống)
- Lời mở đầu
- Mục lục
- Danh mục hình ảnh
- Danh mục bảng biểu
- Danh mục từ viết tắt
- **Chương 1.** Tổng quan đề tài (1.1 – 1.5)
- **Chương 2.** Cơ sở lý thuyết (2.1 – 2.7)
- **Chương 3.** Khảo sát và tiền xử lý dữ liệu (3.1 – 3.8)
- **Chương 4.** Trực quan hóa và phân tích dữ liệu (4.1 – 4.6)
- **Chương 5.** Giải trình kết quả và tư duy phản biện (5.1 – 5.3)
- **Chương 6.** Kết luận và hướng phát triển (6.1 – 6.4)
- Tài liệu tham khảo (định dạng IEEE đánh số)
- Phụ lục A. Các đoạn mã nguồn quan trọng
- Phụ lục B. Công khai việc sử dụng AI

## 5. Yêu cầu kiểm định và bàn giao
- Nhúng trực tiếp toàn bộ biểu đồ hiện có (Seaborn/Matplotlib tĩnh và Plotly xuất độ phân giải cao bằng Kaleido).
- Mọi bảng đều là bảng Word có thể chỉnh sửa (không dùng ảnh chụp DataFrame).
- Kết xuất sang PDF bằng LibreOffice và kiểm tra trực quan từng trang nhằm phát hiện lỗi cắt ảnh, tràn bảng, trang trống thừa, tiêu đề mồ côi, lỗi phông tiếng Việt hoặc số trang.
- Cập nhật `AI_USAGE.md` và ghi nhận nhật ký prompt trong `PROMPTING_LOG.md`.
- Không commit/push khi chưa có yêu cầu rõ ràng.
