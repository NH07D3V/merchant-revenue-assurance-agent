# Dữ liệu đơn demo

Thư mục này chứa dữ liệu mẫu cho các đơn demo. Không commit dữ liệu thật của khách hàng hoặc thông tin nhận dạng cá nhân.

## Danh sách đơn

| Mã đơn | Kịch bản | Kỳ vọng | Trạng thái |
|---|---|---|---|
| ORD-00047 | Đơn chuẩn | Đối soát khớp | Chờ dữ liệu |
| ORD-00373 | Đơn có chênh lệch | Phát hiện và giải thích chênh lệch | Chờ dữ liệu |
| ORD-02186 | Đơn biên / làm tròn VND | Xử lý đúng quy tắc làm tròn | Chờ dữ liệu |
| _Đơn team chọn_ | _Bổ sung sau_ | _Bổ sung sau_ | Chờ dữ liệu |

## Quy ước

- Mỗi đơn một thư mục: `ORD-00047/`.
- Kèm `input.json` (dữ liệu vào) và `expected.json` (kết quả mong đợi) khi có.
- Không đưa `.env`, API key hay dữ liệu khách hàng thật vào đây.
