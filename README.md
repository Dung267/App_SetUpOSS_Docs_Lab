
# 🚀 PyDataClean

![License](https://img.shields.io/badge/license-MIT-blue)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)

## Giới thiệu

PyDataClean là dự án minh họa thư viện Python hỗ trợ
làm sạch dữ liệu và xử lý giá trị khuyết thiếu
trong Pandas DataFrame.

## ⚡ QuickStart - Minimal Working Example

Ví dụ sử dụng API dự kiến:

```python
from pydataclean import AutoCleaner
import pandas as pd

df = pd.DataFrame({
    "name": ["Alice", "Bob", None],
    "age": [25, None, 30]
})

clean_df = AutoCleaner().fit_transform(df)
print(clean_df)
```

## 📦 Cài đặt

Khi thư viện được đóng gói và phát hành:

```bash
pip install pydataclean
```

## 📚 Tài liệu

Xem website tài liệu sau khi triển khai GitHub Pages.

## 🤝 Đóng góp

Đọc [CONTRIBUTING.md](CONTRIBUTING.md)
trước khi gửi Pull Request.

## 📜 Giấy phép

Dự án dự kiến sử dụng giấy phép MIT.
