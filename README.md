# Hệ thống xếp lịch thi

Xếp ca thi bằng tô màu đồ thị, phân phòng bằng luồng cực đại, phân công coi thi bằng luồng có cận
dưới. Mỗi kết quả đi kèm chứng cứ: vì sao không thể dùng ít ca hơn, hoặc nhóm môn nào gây thiếu
phòng.

## Chạy nhanh

Cần Python 3.12 và Node.js 24. Trên PowerShell:

```
python -m venv .venv
.venv\Scripts\pip install -c requirements.lock -e .
npm --prefix web ci
npm --prefix web run build
.venv\Scripts\python -m examtt
```

Mở http://127.0.0.1:8000 rồi bấm **Mở kỳ thi mẫu**.

Trên Linux hoặc macOS, thay `.venv\Scripts\` bằng `.venv/bin/`. Lần đầu xếp lịch mất thêm khoảng
một phút để Numba biên dịch. Tài liệu API nằm ở `/docs`.

Ứng dụng chưa có đăng nhập, nên mặc định chỉ nghe trên máy cục bộ.
