# Báo cáo cá nhân — Võ Tiến Phát-2A202603130

## 1. Thông tin thành viên

- Họ tên: Võ Tiến Phát
- MSSV: `2A202603130`
- Email: `26ai.phatvt@vinuni.edu.vn`
- STT trong nhóm (khớp `1.json`): `1`
- Khúc phụ trách (frame): `0–4` (gối frame `4` với STT `2` — Nguyễn Khánh Tùng)
- Vai trò trong nhóm: Trưởng nhóm (giữ `TEAM.md`, chạy `tools/ghep.py` và `tools/kiem_tra.py`, quản lý repo public, push mốc `Phase 1`, nộp Form Phase 1, kiểm chéo khúc STT `2` frame `4–9`)

## 2. Phần việc phụ trách

- Fork repo đề theo đúng mẫu `K5-L2A-DAY26-VPTT-SequenceTrackingID`, để public, mời 3 đồng đội làm collaborator, điền `TEAM.md` và chép 3 tệp sổ `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md` ra thư mục gốc (`commit 10c084c`).
- Tạo task `P1` trên CVAT local từ `cvat/d26_nhom_backup.zip`, hiệu chỉnh frame `0` và `12` cùng nhóm.
- Gán tay toàn bộ cuboid Phase 1 cho khúc `0–4`, giữ nguyên bản gốc `nop_bai/p1/goc/1.json`, sửa theo kiểm chéo vào `nop_bai/p1/1.json`.
- Kiểm chéo khúc STT `2` (`4–9`), ghép toàn nhóm Phase 1 (`commit 7721425`, `Phase 1`) và Phase 2 (`--track`), chạy `tools/kiem_tra.py` xác nhận đạt `0 lỗi`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Thống nhất với nhóm quy tắc chỉ gán vật thấy trong ảnh camera, không gán xe đạp dựng không người, phân biệt lớp `Van` cho 2 xe thùng/van trên đường và giữ xe `Van` xanh ở F0 vì đầu xe ở `~38.3 m < 40 m` (chỉ tâm khối là `40.73 m`).
- **Phase 1 (cuboid):** Xuất bản gốc `nop_bai/p1/goc/1.json` (`73` khối, `commit 49ee715`), sau đó xóa 3 khối Propagate dư ở frame `5–7` (`commit 742cfda`) và bổ sung đủ 2 `Pedestrian` vỉa hè trái (`x ≈ 21–22, y ≈ 8.1 & 8.6`) trên toàn bộ F0–F4 nâng lên `80` khối (`16` khối/frame, khớp 16/16 vật ở frame gối `4`, `0` lỗi hướng/lớp, `commit d693992`).
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc `4–9` của STT `2` (`94` khối, đạt yêu cầu hướng & lớp) và ghi biên bản vào `KIEM_CHEO.md`; phản hồi đầy đủ 2 góp ý từ STT `4`. Chạy `tools/ghep.py` ghép 4 tệp Phase 1 (`350` khối, `34` dòng `khac_biet_p1.csv`), chốt `nop_bai/p1/nhom.json` và push commit `Phase 1` (`7721425`).
- **Phase 2 (tracking & `gid`):** Cấp loạt `gid` khởi đầu `1..16` cho toàn bộ 16 vật xuất hiện ở khúc `0–4` (`nop_bai/p2/goc/1.json` và bản chuẩn hóa kích thước/cao độ `nop_bai/p2/1.json`: `16` Track), đối khớp bàn giao tại frame gối `4` cho STT `2`, chạy `tools/ghep.py --track` ghép toàn nhóm ra `19` Track (`0` lỗi trong `khac_biet_p2.csv`, `dim_spread = 0.0%`) và kiểm tra `tools/kiem_tra.py --phase 2 --so-nguoi 4` đạt `0 lỗi`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Bản ghép nhóm: `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`
- Ghi nhận khác: `TEAM.md`, `KIEM_CHEO.md`, `SO_ID.csv`, commit `10c084c`, `49ee715`, `742cfda`, `d693992`, `7721425`.

## 5. Tự đánh giá và bài học rút ra

- Dùng `Propagate` (`Cmd+B`) giúp giữ ổn định kích thước giữa các frame trong khúc `0–4`, nhưng cần chú ý số frame để không tràn sang frame ngoài khúc (ban đầu tràn 3 khối ở F5–F7).
- Khi gán vật bị che khuất một phần (như 2 người đi bộ đứng sau hàng xe đỗ bên trái), tuyệt đối không co khối theo phần điểm lộ ra trên LiDAR mà phải kéo đáy chạm vỉa hè theo kích thước thật (`~0.72 × 0.66 × 1.80 m`) để khớp ngay ở frame gối với thành viên kế tiếp.
