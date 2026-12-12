# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | Frame 0 & 4, xe thùng trắng-đỏ (`x=25..32, y=0.3`) và xe xanh đen (`x=37→31, y=3.5`) | Phân biệt lớp `Van` với `Car` / `Truck` | Cả hai thuộc lớp `Van` (xe thùng kín chở hàng hướng `+X` `yaw=0°`, xe van xanh đen hướng `-X` `yaw≈177°`). | STT 2 (Nguyễn Khánh Tùng) |
| 2 | Frame 0 & 4–9, xe đạp dựng cạnh cây (`x≈11.5, y≈-2.4`) và xe đạp đang chạy (`y≈4.1`) | Xe đạp dựng vỉa hè có gán không; kích thước `Cyclist` | Không gán xe đạp dựng không người; chỉ gán `Cyclist` đang di chuyển ngược chiều (`yaw≈-179.5°`), kích thước cố định ~`1.54 × 0.88 × 1.74 m` khớp frame gối 4. | STT 2 (Nguyễn Khánh Tùng) |
| 3 | Frame 4–9, người đi bộ xa lề phải (`x≈20.7→22.1, y≈-9.2`) bị cây che ở F4 & F9 | Có giữ cuboid khi điểm giảm xuống `<10` do bị cây che 1–2 frame giữa chuỗi | Có giữ cuboid ở vị trí nội suy với kích thước thật (`0.76 × 0.70 × 1.80 m`), đặt `occlusion=2` (không co box theo điểm sót) để liền mạch Phase 2. | STT 2 (Nguyễn Khánh Tùng) |
| 4 | Frame 4–9, 2 người đi bộ vỉa hè trái (`x≈21.8→23.2, y≈8.0 & 8.6`) | Bản F4 của STT 1 chưa gán 2 người giữa 2 xe đỗ bên trái | Gán đầy đủ cả 2 `Pedestrian` với `occlusion=1`, `yaw=0°` trên toàn khúc 4–9; STT 1 bổ sung tại frame 4 khi kiểm chéo `khac_biet_p1.csv`. | STT 2 (Nguyễn Khánh Tùng) |
| 5 | Frame 5–9, người đi bộ mép phải ảnh & xe đen thứ 3 lề trái (`x≈31.8, y≈6.2`) | Xử lý vật đi ra khỏi khung camera và xe bị che gần hết | Bật `truncated=có` khi chạm/cắt mép ảnh; ngừng gán ngay khi ra khỏi ảnh camera (P5 từ F7, P4 từ F9). Xe đen #3 gán từ F8–F9 khi lộ rõ `≥20` điểm (`occlusion=2`). | STT 2 (Nguyễn Khánh Tùng) |
| 6 | Frame 0 & 12, cao độ đáy cuboid và ngưỡng 40 m | Chuẩn hóa chạm mặt đường / vỉa hè và ranh giới khoảng cách | Đáy cuboid chạm nền (`z≈-1.75 m` mặt đường/vỉa hè phải, `z≈-1.62 m` vỉa hè trái); không gán vật ngoài 40 m tính từ xe ghi hình. | STT 2 (Nguyễn Khánh Tùng) |
