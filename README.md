# Global Energy Data Visualization (MSSV: 206005727)

Bài thực hành học phần **Trực quan hóa dữ liệu với Python (Data Visualization with Python)**, phân tích và trực quan hóa dữ liệu năng lượng toàn cầu từ bộ dữ liệu thực tế `owid-energy-data.csv` (Our World in Data).

## Thông tin sinh viên & Cá nhân hóa

- **Sinh viên:** Lê Hoàng Duy Minh
- **MSSV:** `079206005727` (giữ nguyên mã 9 số `206005727` cho công thức lấy mẫu)
- **K:** `7` (`K = MSSV % 10 or 10`)
- **Tỷ lệ lấy mẫu (`frac`):** `0.87` (`0.80 + 0.01 * K`)
- **Random state:** `206005727`

## Cấu trúc thư mục

```text
DataVisualize_Lab/
├── BaiThucHanh_206005727.ipynb
├── owid-energy-data.csv
├── AI_USAGE.md
├── README.md
├── requirements.txt
└── figures/
    ├── 01_distribution.png
    ├── 02_comparison_boxplot.png
    ├── 03_comparison_barplot.png
    ├── 04_relationship_scatterplot.png
    ├── 05_correlation_heatmap.png
    └── 06_time_series.png
```

> Lưu ý: Tệp `Huong_Dan_Lam_Bai_Sinh_Vien.docx` không có sẵn trong thư mục làm việc khi triển khai. Sinh viên cần đối chiếu lại với tài liệu hướng dẫn gốc của giảng viên trước khi nộp.

## Công nghệ sử dụng

- Python 3
- NumPy, Pandas
- Matplotlib, Seaborn (6 biểu đồ tĩnh, PNG 300 DPI)
- Plotly (7 biểu đồ tương tác trong Jupyter Notebook, gồm cả Hình 13 Donut)
- Jupyter (`nbformat`, `nbconvert`, `ipykernel`)

## Cài đặt & Chạy lại

```bash
pip install -r requirements.txt
python3 -m nbconvert --to notebook --execute --inplace BaiThucHanh_206005727.ipynb
```

Hoặc mở `BaiThucHanh_206005727.ipynb` bằng Jupyter Lab / VS Code và chọn **Run All**.

## Công khai việc sử dụng AI

Xem chi tiết tại [AI_USAGE.md](AI_USAGE.md).
