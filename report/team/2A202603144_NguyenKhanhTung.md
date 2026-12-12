# Báo cáo cá nhân — Nguyễn Khánh Tùng-2A202603144

## 1. Thông tin thành viên

- Họ tên: Nguyễn Khánh Tùng
- MSSV: `2A202603144`
- Email: `26ai.tungnk2@vinuni.edu.vn`
- STT trong nhóm (khớp `2.json`): `2`
- Khúc phụ trách (frame): `4–9` (gối frame `4` với STT `1` — Võ Tiến Phát, gối frame `9` với STT `3` — Đinh Thành Vinh)
- Vai trò trong nhóm: Giữ guideline (chủ trì chốt quy ước hiệu chỉnh frame `0 & 12`, quản lý `QUYET_DINH.md`, kiểm chéo khúc STT `3` frame `9–15`)

## 2. Phần việc phụ trách

- Hiệu chỉnh độc lập frame `0` và `12`, tổng hợp các ca biên và chốt 6 quy ước nhóm vào `QUYET_DINH.md`.
- Gán tay toàn bộ cuboid Phase 1 cho khúc `4–9` (`nop_bai/p1/goc/2.json` và `nop_bai/p1/2.json`).
- Tham gia kiểm chéo khúc STT `3` (`9–15`) và phối hợp đối khớp frame gối `4` và `9`.
- Gán Track & `gid` Phase 2 cho khúc `4–9` (`nop_bai/p2/goc/2.json` và `nop_bai/p2/2.json`), cấp mới `gid=17` cho xe Mercedes SLK đen bắt đầu xuất hiện từ F08.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Chủ trì tổng hợp và ghi đủ 6 quyết định chuẩn hóa vào `QUYET_DINH.md` (`commit 31d4cec`), gồm: phân loại 2 xe `Van`, bỏ xe đạp dựng không người, giữ kích thước thật khi `occlusion=2`, bổ sung 2 `Pedestrian` vỉa hè trái, quy tắc `truncated=có` / rời khung ảnh camera, và chuẩn hóa cao độ đáy chạm mặt đường/vỉa hè.
- **Phase 1 (cuboid):** Hoàn thiện `94` cuboid trên 6 frame `4–9` (`15–16` khối/frame: phát hiện sớm 2 `Pedestrian` vỉa hè trái và xe `Car #3` từ F08, dừng gán đúng frame khi người đi bộ ra khỏi ảnh camera tại F07 và F09), lưu giữ nguyên `nop_bai/p1/goc/2.json` và `nop_bai/p1/2.json`.
- **Kiểm chéo & sửa lỗi:** Đối khớp với STT `1` tại frame gối `4` (`0` lỗi hướng/lớp, bổ sung 2 `Pedestrian` vỉa hè trái sang `1.json`), kiểm chéo khúc `9–15` của STT `3` (ghi nhận trong `KIEM_CHEO.md`: thiếu `Van` trắng-đỏ, lệch hướng `Cyclist`, thiếu `gid=9,13` tại F9 và `11` khối lệch kích thước `> 15%`), và phối hợp rà soát chuẩn hóa kích thước/cao độ 19 Track ở Phase 2 (`dim_spread = 0.0%`).
- **Phase 2 (tracking & `gid`):** Nhận đủ `16` `gid` (`1..16`) từ STT `1` tại frame `4`, cấp mới `gid=17` (`Car` Mercedes SLK đen) từ F08–F09 (`17` Track trong `nop_bai/p2/goc/2.json` và bản chuẩn hóa `nop_bai/p2/2.json`), bàn giao liền mạch `15` `gid` sang STT `3` tại frame gối `9`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Ghi nhận khác: `QUYET_DINH.md` (6 dòng quy ước), `SO_ID.csv` (`gid=17`), commit `31d4cec`.

## 5. Tự đánh giá và bài học rút ra

- Ghi rõ các ca biên vào `QUYET_DINH.md` ngay từ đầu giúp 2 khúc đầu (`0–4` và `4–9`) đạt độ khớp cao (`0` lỗi lớp và `0` lỗi hướng tại frame gối `4`).
- Cần đưa thêm bảng kích thước mẫu cố định cho `Pedestrian` (`~0.76 × 0.70 × 1.80 m`) vào sổ quyết định trước khi cả nhóm gán độc lập để tránh sai lệch kích thước `> 15%` ở frame nối `9`.
