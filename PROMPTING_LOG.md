# Nhật ký Prompting (`PROMPTING_LOG.md`)

> Lưu ý minh bạch: Tệp `PROMPTING_LOG.md` của Giai đoạn 1 (xây dựng notebook `BaiThucHanh_206005727.ipynb`) không có sẵn trong thư mục làm việc khi bắt đầu Giai đoạn 2. Nhật ký chi tiết về những công việc AI đã hỗ trợ ở Giai đoạn 1 được lưu tóm tắt tại [AI_USAGE.md](AI_USAGE.md). Tệp này ghi nhận trung thực quá trình tương tác của **Giai đoạn 2 (Tạo báo cáo học thuật Microsoft Word)**.

## Giai đoạn 2 — Academic Report Generation (2026-12-28)

### Prompt 1 — Yêu cầu tạo báo cáo học thuật `.docx`
- **Tóm tắt yêu cầu của sinh viên:** Yêu cầu tạo báo cáo tiểu luận đại học tiếng Việt hoàn chỉnh ở định dạng Microsoft Word (`report/BaoCao_TieuLuan_206005727.docx`) cho học phần **Trực quan hóa dữ liệu với Python**, đề tài **TRỰC QUAN HÓA DỮ LIỆU NĂNG LƯỢNG TOÀN CẦU BẰNG PYTHON**.
- **Thông tin cá nhân hóa:** Sinh viên Lê Hoàng Duy Minh, MSSV `079206005727` (`MSSV = 206005727`, `K = 7`, `frac = 0.87`, `random_state = 206005727`).
- **Yêu cầu chính:**
  - Khảo sát toàn bộ tệp dự án trước khi viết (`owid-energy-data.csv`, `BaiThucHanh_206005727.ipynb`, `figures/`, `AI_USAGE.md`, `README.md`, v.v.).
  - Định dạng Word chuẩn: A4 dọc, lề trái 3 cm / phải 2 cm / trên 2 cm / dưới 2 cm, Times New Roman xuyên suốt (nội dung 14 pt, tiêu đề chương 16 pt đậm chữ hoa, mục cấp 2 16 pt đậm, mục cấp 3 14 pt đậm, bảng 14 pt, chú thích bảng đậm trên bảng, chú thích hình nghiêng dưới hình), căn đều hai bên, giãn dòng 1.5, thụt đầu dòng 1.27 cm, khoảng cách sau đoạn 6 pt.
  - Trang bìa đầu tiên hoàn toàn trống (không chữ, không số trang, có ngắt phân vùng).
  - Đánh số trang tự động `PAGE` bằng chữ số Ả Rập bắt đầu từ trang 1 ngay sau trang bìa, đặt giữa phía dưới.
  - Mục lục tự động (Heading 1, 2, 3), Danh mục hình ảnh, Danh mục bảng biểu, Danh mục từ viết tắt.
  - Đầy đủ 6 chương, Tài liệu tham khảo (IEEE), Phụ lục A (mã nguồn chọn lọc Times New Roman 14 pt), Phụ lục B (công khai AI).
  - Nhúng toàn bộ biểu đồ hiện có (Seaborn/Matplotlib tĩnh và Plotly xuất độ phân giải cao bằng Kaleido).
  - Kiểm định trực quan bằng cách kết xuất sang PDF và xem ảnh trang.
- **Đặc tả đầy đủ:** Đã lưu tại [MASTER_PROMPT_REPORT.md](MASTER_PROMPT_REPORT.md).
- **Hành động & kết quả kiểm chứng:**
  - Phát hiện thiếu `Huong_Dan_Lam_Bai_Sinh_Vien.docx`, `MASTER_PROMPT.md` và `PROMPTING_LOG.md` gốc trong thư mục làm việc; ghi nhận minh bạch trong báo cáo.
  - Xác nhận notebook hoàn thiện có **13 biểu đồ** (6 ảnh tĩnh Seaborn + 7 biểu đồ Plotly; biểu đồ Matplotlib Pie Chart đã được loại bỏ ở Giai đoạn 1 theo `AI_USAGE.md`).
  - Phát hiện lỗi định dạng nhãn cột `%,.0f TWh` trên tệp ảnh gốc `figures/03_comparison_barplot.png`; đã tái xuất bản sạch có nhãn số liệu đúng vào `report/figures/03_comparison_barplot.png` mà không sửa đổi notebook hay ảnh gốc.
  - Xuất đầy đủ 7 biểu đồ Plotly ở độ phân giải cao bằng Kaleido vào `report/figures/`, bổ sung 3 hình minh họa từ dữ liệu thực tế (sơ đồ quy trình, so sánh trước/sau `log1p`, đánh dấu điểm ngoại lệ `China (2024)`).
  - Xây dựng tệp `report/BaoCao_TieuLuan_206005727.docx` bằng `python-docx` và kiểm tra kết xuất PDF bằng LibreOffice Writer.
