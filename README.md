# Phân tích dữ liệu doanh số bán hàng

Notebook phân tích dữ liệu giao dịch bán hàng, từ kiểm tra chất lượng dữ liệu đến chuẩn bị dữ liệu cho phân tích.

## Xem nhanh

```mermaid
flowchart LR
  N0["Giao dịch"] -->   N1["Kiểm tra chất lượng"] -->   N2["Làm sạch"] -->   N3["Phân tích"]
```

[Xem notebook và kết quả đã lưu](demo_DoAn.ipynb). Bắt đầu ở phần tiền xử lý để thấy cách nhóm rà giá trị trống, số lượng âm và đơn giá không dương.

## Bắt đầu

Mở notebook trong Jupyter và xem ô đọc dữ liệu để biết cách bố trí tệp đầu vào. GitHub có thể hiển thị notebook mà không cần chạy Python.
