
# Technical Reference: AutoCleaner

## Tổng quan

AutoCleaner là lớp làm sạch dữ liệu
được mô tả trong API mẫu của bài lab.

## Phương thức

`fit_transform(data_frame)`

### Tham số

| Tên | Kiểu dữ liệu | Mô tả |
|---|---|---|
| data_frame | pandas.DataFrame | Dữ liệu đầu vào |

### Giá trị trả về

`pandas.DataFrame`: dữ liệu sau khi xử lý.

### Ví dụ

```python
cleaner = AutoCleaner()
result = cleaner.fit_transform(df)
```

### Exceptions

Chưa được xác định trong đặc tả mẫu.
Cần đối chiếu mã nguồn khi triển khai.
