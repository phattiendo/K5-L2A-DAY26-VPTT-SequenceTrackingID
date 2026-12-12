# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: **VPTT** (`K5 · L2A`)
- Số thành viên: **4**
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)
  - STT `1` — Võ Tiến Phát (`2A202603130`, frame `0–4`, Trưởng nhóm)
  - STT `2` — Nguyễn Khánh Tùng (`2A202603144`, frame `4–9`, Giữ guideline)
  - STT `3` — Đinh Thành Vinh (`2A202603044`, frame `9–15`, Giữ sổ ID)
  - STT `4` — Phạm Đức Thọ (`2A202603182`, frame `15–24`, QC kiêm báo cáo & kiểm hướng/kích thước)

## 2. Quy trình phối hợp và hiệu chỉnh

Cả 4 thành viên dựng chung repo fork công khai `K5-L2A-DAY26-VPTT-SequenceTrackingID`, khởi tạo 3 sổ ở thư mục gốc ([QUYET_DINH.md](../../QUYET_DINH.md), [SO_ID.csv](../../SO_ID.csv), [KIEM_CHEO.md](../../KIEM_CHEO.md)) và tạo task `P1` từ `cvat/d26_nhom_backup.zip` trên CVAT local (`2.81.0` / `2.82.1`).

Trong bước hiệu chỉnh frame `0` và frame `12`, nhóm thống nhất 6 quy ước cốt lõi trong [QUYET_DINH.md](../../QUYET_DINH.md):
1. Phân biệt lớp `Van` cho cả xe thùng kín quảng cáo trắng-đỏ giữa đường (`yaw ≈ 0°`) và xe van VW xanh dương chạy ngược chiều (`yaw ≈ 177°`).
2. Không gán xe đạp dựng cạnh gốc cây không người lái; chỉ gán `Cyclist` đang di chuyển ngược chiều (`~1.54 × 0.88 × 1.74 m`).
3. Giữ nguyên kích thước thật khi vật bị che một phần hoặc bị cây che 1–2 frame (không co cuboid theo đám điểm sót), đặt `occlusion = 2`.
4. Bổ sung đủ 2 `Pedestrian` đứng trên vỉa hè trái giữa 2 xe đỗ (`x ≈ 21–24, y ≈ 8.0 & 8.6`).
5. Bật `truncated = có` khi vật chạm mép ảnh camera và dừng gán ngay khi vật đi ra khỏi khung ảnh camera.
6. Chuẩn hóa cao độ đáy cuboid chạm nền (`z ≈ -1.75 m` lòng đường/vỉa hè phải, `z ≈ -1.62 m` vỉa hè trái ở đầu chuỗi) và áp dụng phạm vi `≤ 40 m` tính theo phần thân/đầu vật nằm trong vùng gán.

## 3. Số liệu bất đồng trước và sau xử lý

Số liệu trích trực tiếp từ `tools/ghep.py` trên bản nộp Phase 1 (commit `7721425`, `350` khối) và bản ghép Phase 2 (`--track`, `18` Track):

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 34 | 34 *(2 lỗi ở F4 đã giảm từ thiếu vật sang lệch kích thước; giữ nguyên mốc commit `7721425`)* | `kích thước lệch quá 15%` (20 dòng tại F4/F9/F15), `chỉ một người gán` (13 dòng, chủ yếu vật ra ngoài khung camera ở F15), `khác lớp: Van / Truck` (1 dòng tại F15) |
| Phase 2 (`khac_biet_p2.csv`) | 0 *(sau khi đồng bộ `18` Track từ `nhom_p1.json`, thống nhất lớp `Van`/`Car` và lọc `68` khối trùng/ngoài ảnh camera ở F16–F24)* | 0 | Đã xử lý triệt để trước khi ghép cuối: lệch lớp `Van/Truck` trên `gid=3`, lệch lớp `Car/Van` trên `gid=17`, 2 box trùng khung (`gid=2` F16, `gid=15` F19) và 66 khối ngoài khung camera ở F16–F24 |

## 4. Ba ca khó nhất

1. **Xe Mercedes SLK mui trần đen đỗ thứ 3 bên trái (`gid=17`, F08–F24):** Xuất hiện rõ ở F08–F15 (`Car`), sau đó bị xe van VW xanh dương (`gid=4`) đi ngang che khuất hoàn toàn trong 5 frame F16–F20 rồi lộ lại rõ ràng ở F21–F24. Ở Phase 1, khúc 4 bị nhầm thành `Van` ở F21–F24. Sang Phase 2, nhóm đối chiếu trực tiếp ảnh camera F15–F24, chốt giữ nguyên **một Track duy nhất `gid=17` lớp `Car`**, đặt trạng thái ẩn/ngoài vùng nhìn trong đoạn bị che F16–F20 và nối liền sang F21–F24 để không vỡ Track.
2. **Xe thùng quảng cáo trắng-đỏ giữa đường (`gid=3`, F00–F24):** Hình dáng gần giống xe tải cỡ nhỏ nên ở Phase 1 có bất đồng giữa `Van` (STT 1–3) và `Truck` (STT 4, kích thước `6.83 × 2.50 × 2.32 m`). Nhóm đối chiếu Mục 1 [QUYET_DINH.md](../../QUYET_DINH.md), thống nhất xuyên suốt 25 frame là lớp **`Van`** với `gid=3` để tránh lỗi `một gid có nhiều lớp`.
3. **2 người đi bộ vỉa hè trái (`gid=6, 7`, F00–F15) và ranh giới vật rời khung ảnh camera (F13–F24):** Hai người đi bộ đứng sau hàng xe đỗ bên trái chỉ lộ nửa thân trên nên ban đầu bị sót ở bản gốc F0–F4 của STT 1 và bị co kích thước theo điểm sót (`0.36 × 0.62 × 1.06 m` vs `0.72 × 0.66 × 1.80 m`). Đồng thời, nhóm 5 người đi bộ vỉa hè phải (`gid=8..12`), người áo trắng (`gid=13`), `Car` #1 (`gid=1`), `Car` #2 (`gid=2`) và `Van` xanh (`gid=4`) lần lượt đi ra khỏi mép ảnh camera trong khi point cloud LiDAR vẫn còn điểm ở rìa/phía sau xe. Nhóm rà từng ảnh `rgb.jpg` ở F15–F24 để chốt đúng `frame_cuoi` cho từng `gid` trong [SO_ID.csv](../../SO_ID.csv) (loại bỏ `68` khối ngoài camera/trùng lặp ở F16–F24 khi sang Phase 2).

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và 4 báo cáo cá nhân:
- [2A202603130_VoTienPhat.md](2A202603130_VoTienPhat.md) — STT `1` (Trưởng nhóm, khúc `0–4`)
- [2A202603144_NguyenKhanhTung.md](2A202603144_NguyenKhanhTung.md) — STT `2` (Giữ guideline, khúc `4–9`)
- [2A202603044_DinhThanhVinh.md](2A202603044_DinhThanhVinh.md) — STT `3` (Giữ sổ ID, khúc `9–15`)
- [2A202603182_PhamDucTho.md](2A202603182_PhamDucTho.md) — STT `4` (QC & báo cáo, khúc `15–24`)

## 6. Nếu làm lại (đề xuất bổ sung guideline)

1. **Chốt sớm bảng kích thước chuẩn theo từng vật mẫu ngay ở CP2:** Lỗi gặp nhiều nhất trong `khac_biet_p1.csv` là `kích thước lệch quá 15%` (20/34 dòng), chủ yếu do mỗi người vẽ `Pedestrian` với cỡ hộp mặc định khác nhau (`0.55–1.00 m`). Nên chốt khung kích thước chuẩn (`Pedestrian ~0.75 × 0.70 × 1.80 m`) ngay sau frame 0 & 12 để giảm 60% lỗi ghép.
2. **Quy ước kiểm tra ảnh camera bắt buộc trước khi Propagate:** Khi dùng `Propagate` qua nhiều frame (như khúc `15–24`), rất dễ để sót khối cho vật đã đi ra khỏi khung ảnh camera dù vẫn còn điểm LiDAR phía sau xe. Cần kiểm song song ảnh camera ở mọi frame cuối của vật.
3. **Thống nhất cách tính ranh giới 40 m:** Ghi rõ trong guideline là tính theo **mặt gần nhất / điểm LiDAR của vật** hay **tâm cuboid** để tránh tranh cãi ở ca biên như xe `Van` tại F0 (`tâm 40.73 m`, đầu xe `~38.3 m`).
