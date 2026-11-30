
# How-To: Xử lý giá trị Null tùy chỉnh

## Vấn đề

Cần thay giá trị Null trong cột age bằng 0
và cột name bằng "Unknown".

## Giải pháp với Pandas

```python
import pandas as pd

df = pd.DataFrame({
    "name": ["Alice", None],
    "age": [25, None]
})

df = df.fillna({
    "name": "Unknown",
    "age": 0
})

print(df)
```

## Kết quả

- Cột name: Null được thay bằng Unknown.
- Cột age: Null được thay bằng 0.
