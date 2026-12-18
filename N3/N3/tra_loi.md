# Trả lời N3

| Quy tắc | Bộ chọn | Số phần tử khớp | Vì sao không dùng bộ chọn rộng hơn |
|---|---|---:|---|
| Phông chữ và màu tiêu đề | `h1, h2` | 4 (1 h1, 3 h2) | Gom đúng hai loại tiêu đề được yêu cầu, thay vì dùng `*` hay `body` làm thay đổi thêm các phần tử không liên quan. |
| Mốc giờ cấp 1 | `.schedule > li` | 4 | Con trực tiếp của danh sách lịch chỉ lấy các mốc giờ cấp 1, không làm thay đổi danh sách giải thưởng và lưu ý. |
| Trận cấp 2 | `.schedule ul li` | 4 | Chỉ lấy các mục `li` trong danh sách con của lịch thi đấu, không ảnh hưởng mốc giờ cấp 1 hoặc danh sách ngoài lịch. |
