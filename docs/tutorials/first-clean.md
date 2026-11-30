
# Tutorial: Làm sạch DataFrame đầu tiên

## Mục tiêu

Tìm hiểu cách xử lý dữ liệu khuyết thiếu
trong Pandas DataFrame.

## Bước 1: Chuẩn bị

Cài đặt pandas:

```bash
pip install pandas
```

## Bước 2: Tạo dữ liệu

```python
import pandas as pd

df = pd.DataFrame({
    "name": ["Alice", None, "Bob"],
    "age": [25, 30, None]
})

print(df)
```

## Bước 3: Làm sạch dữ liệu

Ví dụ sử dụng API dự kiến:

```python
from pydataclean import AutoCleaner

clean_df = AutoCleaner().fit_transform(df)
print(clean_df)
```

## Kết quả

Dữ liệu được xử lý dựa trên quy tắc
làm sạch được cấu hình trong AutoCleaner.
