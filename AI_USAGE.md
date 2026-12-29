# Công khai việc sử dụng AI (`AI_USAGE.md`)

Tài liệu này ghi nhận trung thực việc sử dụng công cụ AI trong quá trình xây dựng bài thực hành **Global Energy Data Visualization** (MSSV: `206005727`, `K = 7`).

## 1. Công cụ AI sử dụng

- **Trợ lý AI / Agent:** Antigravity (trên môi trường lập trình tích hợp).
- **Mô hình:** Gemini Helium (Low) (xây dựng bản ban đầu) và Gemini Neon (Medium) (rà soát, sửa lỗi và kiểm chứng lại).

## 2. Mục đích sử dụng AI

AI được sử dụng để hỗ trợ:
- Phân tích yêu cầu đề bài và lập kế hoạch triển khai theo quy trình Diminn (`Define → Design → Breakdown → Build MVP → Implement → Test → Refactor → Validate → Review → Document`).
- Kiểm tra môi trường Python và cấu trúc thực tế của tệp `owid-energy-data.csv`.
- Cài đặt thư viện còn thiếu (`seaborn`).
- Soạn thảo mã Python và nội dung Markdown tiếng Việt cho notebook `BaiThucHanh_206005727.ipynb` (tiền xử lý, biến đổi NumPy, thống kê mô tả, 14 biểu đồ Seaborn/Matplotlib/Plotly).
- Chạy thực thi toàn bộ notebook và kiểm chứng các kết quả đầu ra.
- Soạn thảo tài liệu `README.md`, `requirements.txt` và `AI_USAGE.md`.

## 3. Nhật ký sử dụng AI

| Công việc | Nội dung AI hỗ trợ | Kết quả | Trạng thái kiểm chứng |
|---|---|---|---|
| Kiểm tra môi trường & dữ liệu | Kiểm tra phiên bản thư viện, kích thước CSV, 15 cột dự kiến, khoảng năm, độ dài `iso_code`. | Phát hiện thiếu `seaborn`; xác nhận 23,232 dòng x 130 cột; đủ 15 cột dự kiến; không có `Huong_Dan_Lam_Bai_Sinh_Vien.docx` trong thư mục. | Đã kiểm chứng tự động bằng Python. |
| Cài đặt thư viện | Cài đặt `seaborn` 0.13.2 bằng `pip`. | `import seaborn` thành công. | Đã kiểm chứng tự động. |
| Xây dựng Notebook | Tạo `BaiThucHanh_206005727.ipynb` gồm 17 mục, 14 biểu đồ (7 tĩnh 300 DPI + 7 Plotly tương tác), trả lời 3 câu hỏi giải trình. | Notebook JSON hợp lệ (35 cells). | Đang/đã kiểm chứng bằng `nbconvert --execute`. |
| Tài liệu hóa | Tạo `README.md`, `requirements.txt`, `AI_USAGE.md`. | Đầy đủ tệp theo cấu trúc yêu cầu. | Cần sinh viên rà soát lần cuối. |
| Rà soát & sửa lỗi | Kiểm tra đối chiếu từng yêu cầu: phát hiện Hình 11 chưa dùng `sns.lineplot()`, Hình 13 dùng `ax.pie()` thay vì `plt.pie()`, Mục 15 chưa trích dẫn số liệu trực tiếp trong văn bản Markdown và cảnh báo `MissingIDFieldWarning` của `nbformat`. | Sửa Hình 11 sang `sns.lineplot()` có `units="segment"` để giữ ngắt nét năm khuyết; sửa Hình 13 sang `plt.pie()`; bổ sung trích dẫn đầy đủ số liệu thực tế trong Mục 15; chuẩn hóa cell IDs bằng `nbformat.v4`. | Đã chạy lại `nbconvert --execute` và kiểm chứng. |
| Tinh chỉnh biểu đồ theo yêu cầu sinh viên | Sửa lỗi chồng chữ trên Hình 13 (`07_composition.png`), cập nhật tiêu đề 14 biểu đồ hiển thị đầy đủ MSSV `079206005727` (giữ nguyên công thức 9 số `K = 7`, `random_state = 206005727`), và đổi Hình 03 (cùng Hình 05) sang bảng 8 màu theo quốc gia. | Hình 13 dùng legend kèm tỷ trọng & sản lượng, không còn trùng chữ; toàn bộ 14 biểu đồ hiển thị `MSSV: 079206005727 \| K = 7`; Hình 03 & Hình 05 đồng bộ 8 màu. | Đã chạy lại `nbconvert --execute` và kiểm tra trực quan ảnh PNG. |
| Cập nhật Nhóm 5 & màu Hình 03/05 | Xóa biểu đồ Matplotlib Pie (Hình 13 cũ) và ảnh cũ `07_composition.png`, đổi Plotly Donut (Hình 14 cũ) thành Hình 13, tăng độ đa dạng bảng 8 màu cho Hình 03 & Hình 05, dọn sạch toàn bộ ảnh cũ trong `figures/` trước khi chạy lại. | Còn tổng cộng 13 biểu đồ (6 ảnh tĩnh PNG 300 DPI mới + 7 biểu đồ tương tác Plotly), tất cả mang tiêu đề `MSSV: 079206005727 \| K = 7`. | Đã chạy lại `nbconvert --execute` và kiểm chứng. |
| Chuẩn hóa nhãn hiển thị biểu đồ | Rà soát tất cả biểu đồ và thay thế tên cột kỹ thuật có dấu gạch dưới (`log_energy`, `energy_level`, `primary_energy_consumption`, `energy_per_capita`, `electricity_generation`, `greenhouse_gas_emissions`, `population`, `gdp`) trên Hình 01, 02, 09, 10 sang tên chỉ số tiếng Việt tự nhiên. | Toàn bộ 13 biểu đồ hiển thị nhãn tiếng Việt rõ ràng, không còn tên biến có dấu gạch dưới trên trục hay tiêu đề. | Đã chạy lại `nbconvert --execute` và kiểm chứng ảnh PNG. |

## 4. Phạm vi đóng góp của AI và sinh viên

- **Mã nguồn do AI tạo:** Toàn bộ script sinh notebook, các cell mã Python và các chú thích/diễn giải khung trong `BaiThucHanh_206005727.ipynb`.
- **Kết quả được kiểm chứng tự động:** Tính tự động `K = 7`, `frac = 0.87`, tính tái lập của phép lấy mẫu `random_state = 206005727`, kích thước dữ liệu qua từng bước, sự tồn tại của 6 tệp PNG trong `figures/` và việc thực thi toàn bộ notebook.
- **Nội dung sinh viên ĐÃ rà soát:** *(Chưa có — cập nhật sau khi sinh viên tự đọc và kiểm tra.)*
- **Nội dung CẦN sinh viên tự kiểm chứng và chịu trách nhiệm:**
  1. Đối chiếu toàn bộ yêu cầu với tệp gốc `Huong_Dan_Lam_Bai_Sinh_Vien.docx` (không có trong thư mục khi AI chạy).
  2. Tự đọc hiểu và có khả năng giải thích lại từng bước xử lý dữ liệu, biến đổi NumPy (`np.where`, `np.log1p`, `np.percentile`), xử lý `NaN` và `connectgaps=False` trên biểu đồ chuỗi thời gian.
  3. Kiểm tra lại lập luận thực tế cho điểm ngoại lệ ở Câu hỏi 3 và tự chỉnh sửa theo cách diễn đạt cá nhân trước khi nộp bài.

## 5. Kiểm chứng kết quả

- Notebook được thực thi từ kernel mới bằng lệnh:
  ```bash
  python3 -m nbconvert --to notebook --execute --inplace BaiThucHanh_206005727.ipynb
  ```
- Tính tái lập được kiểm chứng trực tiếp trong notebook bằng `df_206005727.equals(df_sample_check_206005727)`.
- Hạn chế còn tồn tại: Tệp `Huong_Dan_Lam_Bai_Sinh_Vien.docx` không có sẵn trong workspace khi thực hiện nên AI bám theo bản mô tả yêu cầu chi tiết do người dùng cung cấp trong prompt.

## 6. Cập nhật Giai đoạn 2 — Biên soạn báo cáo học thuật Microsoft Word (`.docx`)

Trong Giai đoạn 2 (2026-12-28), công cụ AI Antigravity tiếp tục được sử dụng để hỗ trợ chuyển hóa kết quả thực hành từ notebook thành báo cáo tiểu luận học thuật tiếng Việt `report/BaoCao_TieuLuan_206005727.docx`:

| Công việc | Nội dung AI hỗ trợ | Kết quả | Trạng thái kiểm chứng |
|---|---|---|---|
| Kiểm tra nguồn dữ liệu | Đọc và đối chiếu `BaiThucHanh_206005727.ipynb`, `owid-energy-data.csv`, `figures/`, `README.md`, `AI_USAGE.md`. | Xác nhận 13 biểu đồ thực tế (6 tĩnh + 7 Plotly), không có `Huong_Dan_Lam_Bai_Sinh_Vien.docx`, `MASTER_PROMPT.md` và `PROMPTING_LOG.md` giai đoạn 1. | Đã kiểm chứng tự động bằng Python. |
| Xuất ảnh độ phân giải cao | Sao chép 5 ảnh tĩnh sạch, tái xuất ảnh `report/figures/03_comparison_barplot.png` (sửa lỗi hiển thị chuỗi `%,.0f TWh` trên ảnh gốc mà không sửa notebook), xuất 7 biểu đồ Plotly bằng Kaleido, tạo 3 hình minh họa bổ sung (sơ đồ quy trình, so sánh `log1p`, đánh dấu ngoại lệ `China 2024`). | 16 ảnh PNG sắc nét trong `report/figures/`. | Đã kiểm tra trực quan ảnh mẫu. |
| Tạo báo cáo Word `.docx` | Sinh tệp `report/BaoCao_TieuLuan_206005727.docx` bằng `python-docx` theo chuẩn A4, lề 3–2–2–2 cm, Times New Roman xuyên suốt, nội dung 14 pt giãn dòng 1.5, trang bìa đầu trống hoàn toàn, đánh số trang tự động `PAGE` từ trang 1 sau bìa, trường `TOC` tự động, 6 chương, Tài liệu tham khảo IEEE và 2 phụ lục. | Tệp `.docx` hoàn chỉnh, có thể chỉnh sửa trực tiếp trong Microsoft Word. | Đã kết xuất PDF bằng LibreOffice và kiểm tra bố cục trang. |
| Ghi nhận tài liệu | Tạo `MASTER_PROMPT_REPORT.md`, `PROMPTING_LOG.md` và cập nhật `AI_USAGE.md`. | Đầy đủ hồ sơ công khai AI và nhật ký prompt Giai đoạn 2. | Cần sinh viên rà soát lần cuối. |

**Nội dung sinh viên CẦN tự thực hiện trước khi nộp báo cáo:**
1. Thiết kế trang bìa chính thức tại trang đầu tiên đang để trống.
2. Mở tệp `report/BaoCao_TieuLuan_206005727.docx` trong Microsoft Word, nhấn chuột phải vào vùng **Mục lục** → chọn **Update Field** để Word tính lại số trang chính xác.
3. Đối chiếu toàn bộ báo cáo với tệp hướng dẫn gốc `Huong_Dan_Lam_Bai_Sinh_Vien.docx` và rà soát lại văn phong cá nhân.
4. *(Tùy chọn)* Sửa lại chuỗi định dạng nhãn `ax.bar_label(..., labels=[...])` trong notebook gốc nếu muốn tệp `figures/03_comparison_barplot.png` ngoài thư mục `report/` cũng hết lỗi `%,.0f TWh`.
