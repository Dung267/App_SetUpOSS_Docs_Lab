
# Contributing Guide

Cảm ơn bạn đã quan tâm đến PyDataClean.

## 1. Thiết lập môi trường

```bash
python -m venv .venv
```

Trên Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

Cài các dependency của dự án khi đã được khai báo.

## 2. Quy tắc commit

Sử dụng Conventional Commits:

- feat: thêm tính năng
- fix: sửa lỗi
- docs: cập nhật tài liệu

Ví dụ:

```bash
git commit -m "docs: add installation guide"
```

## 3. Kiểm thử

Trước khi tạo Pull Request:

```bash
python -m pytest
```

Chỉ chạy được khi dự án đã có test và cài pytest.

## 4. Pull Request

1. Tạo branch mới.
2. Thực hiện thay đổi.
3. Cập nhật tài liệu liên quan.
4. Chạy các bước kiểm tra.
5. Tạo PR và yêu cầu review.
