# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| Phase 1 | STT 4 (Thọ) → STT 1 (Phát) | 4 (và kiểm tra 0–3) | 2 Pedestrian vỉa hè trái (`x≈22.0, y≈8.0 & 8.6`) | Thiếu 2 người đi bộ giữa 2 xe đỗ bên trái so với `2.json` và Mục 4 `QUYET_DINH.md` | Đã bổ sung 2 Pedestrian (F0–F4) trong `nop_bai/p1/1.json` |
| Phase 1 | STT 4 (Thọ) → STT 1 (Phát) | 0 | Van (`x≈40.6, y≈3.3`) | Khoảng cách tâm `40.73 m` vượt ngưỡng 40 m theo Mục 6 `QUYET_DINH.md`, cần xác nhận lại | Đã xác nhận giữ lại (đầu xe ~`38.3 m < 40 m`, chỉ tâm khối `40.73 m`) |
| Phase 1 | STT 1 (Phát) → STT 2 (Tùng) | 4–9 | Toàn bộ khúc 4–9 (`15–16` vật/frame) & frame gối 4 | Kiểm tra đối chiếu `2.json` theo `GUIDELINE.md` và `QUYET_DINH.md`: đủ vật trong ảnh camera, đúng lớp và hướng (`0` lỗi hướng/lớp tại F4); thống nhất bổ sung 2 `Pedestrian` vỉa hè trái (`x≈22.0, y≈8.0 & 8.6`) vào `1.json` | Đã đối khớp (STT 2 đạt, STT 1 đã bổ sung 2 Pedestrian) |
| Phase 1 | STT 3 (Vinh) → STT 4 (Thọ) | 15–24 | Xe van xanh đen (`x=27.4→18.4, y=3.7→4.1`) | Gán sai lớp thành `Car` (trái Mục 1 `QUYET_DINH.md` chốt `Van`, lệch lớp tại frame gối 15) | Đã sửa (`Van` F15–F24) |
| Phase 1 | STT 3 (Vinh) → STT 4 (Thọ) | 15–24 | Xe thùng trắng-đỏ giữa đường (`x=38.8→47.6, y≈0.1`) | Gán sai lớp thành `Truck` (trái Mục 1 `QUYET_DINH.md` chốt `Van`) và kích thước lớn (`6.83×2.50×2.32 m`) | Chưa sửa |
| Phase 1 | STT 3 (Vinh) → STT 4 (Thọ) | 15–24 | `Cyclist` (`x=14.0→4.4`), `Car #1` (`x≈15.5, y≈6.3`), 5 `Pedestrian` gần lề phải (`x≈16.1→19.4, y≈-4.6..-8.0`) | Các vật này đã đi ra khỏi khung ảnh camera từ F13–F14 (chỉ còn trong LiDAR phía sau xe), cần xóa theo `GUIDELINE.md` mục 1 & Mục 5 `QUYET_DINH.md` | Đã xóa `Cyclist` F15–F24 |
| Phase 1 | STT 3 (Vinh) → STT 4 (Thọ) | 15–16 | 2 `Pedestrian` vỉa hè trái (`x≈24.2, y≈8.5 & 8.8`) | Vẫn nhìn thấy rõ cạnh xe Mercedes đen trong ảnh camera F15–F16 nhưng bị sót chưa gán | Chưa sửa |
| Phase 1 | STT 3 (Vinh) → STT 4 (Thọ) | 15–24 | `Car #3` đen đỗ lề trái (`x≈31–32, y≈6.8–7.1`) | Sót ở F15–F16 (vẫn thấy sau xe van xanh đen); F21–F24 gán nhầm lớp thành `Van` (`3.71×1.36×1.20 m`) thay vì `Car` | Chưa sửa |
| Phase 1 | STT 3 (Vinh) → STT 4 (Thọ) | 16 | `Car #2` đen lề trái (`x≈23.5–23.6, y≈6.3–6.5`) | Trùng 2 khối `Car` chồng lên nhau cho cùng 1 xe (`4.29×1.89×1.46 m`) | Chưa sửa |
| Phase 1 | STT 3 (Vinh) → STT 4 (Thọ) | 15–24 | Các vật bị che/cắt mép (`Pedestrian` mép phải F15, `Van` xanh đen F20, v.v.) | Thiếu thuộc tính `truncated=có` và `occlusion=1/2` ở hầu hết các frame F15–F20 | Chưa sửa |
