# Báo cáo cá nhân — Phạm Đức Thọ-2A202603182

## 1. Thông tin thành viên

- Họ tên: Phạm Đức Thọ
- MSSV: `2A202603182`
- Email: `26ai.thopd@vinuni.edu.vn`
- STT trong nhóm (khớp `4.json`): `4`
- Khúc phụ trách (frame): `15–24` (gối frame `15` với STT `3` — Đinh Thành Vinh)
- Vai trò trong nhóm: QC (giữ `KIEM_CHEO.md`, kiểm chéo khúc STT `1` frame `0–4`, kiêm kiểm hướng/kích thước ở các frame gối và tổng hợp `report/team/group_report.md`)

## 2. Phần việc phụ trách

- Tham gia hiệu chỉnh frame `0` và `12` cùng cả nhóm.
- Gán tay toàn bộ cuboid Phase 1 cho 10 frame cuối `15–24` (`nop_bai/p1/goc/4.json` và bản sửa `nop_bai/p1/4.json`).
- Kiểm chéo khúc `0–4` của STT `1` và ghi nhận biên bản vào `KIEM_CHEO.md`.
- Hoàn thiện Phase 2 tracking cho khúc `15–24` (`nop_bai/p2/goc/4.json` và `nop_bai/p2/4.json`), cấp `gid=18` (F18–F24) và `gid=19` (F21–F24), và tổng hợp báo cáo nhóm `report/team/group_report.md`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tham gia rà soát phạm vi 40 m và số lượng vật trên ảnh camera so với point cloud.
- **Phase 1 (cuboid):** Xuất bản gốc `nop_bai/p1/goc/4.json` (`146` khối trên F15–F24, `commit 9c995fc`), sau đó sửa theo góp ý kiểm chéo từ STT `3` (đổi lớp xe VW xanh từ `Car` sang `Van` trên F15–F24 và xóa `Cyclist` đã ra khỏi khung camera, `commit f3de165`), đưa `nop_bai/p1/4.json` còn `138` khối.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc `0–4` của STT `1`, phát hiện thiếu 2 `Pedestrian` vỉa hè trái ở F4 và cảnh báo ca biên xe `Van` F0 (`40.73 m`), ghi đủ vào `KIEM_CHEO.md` (`commit 1486f17`). Tổng hợp đầy đủ tiến độ sửa lỗi Phase 1 & Phase 2 trong `KIEM_CHEO.md` và `report/team/group_report.md`.
- **Phase 2 (tracking & `gid`):** Hoàn thiện khúc `15–24` (bản gốc `nop_bai/p2/goc/4.json` gồm `8` Track + `3` `CUBOID SHAPE` tại F15, sau đó chuẩn hóa trong `nop_bai/p2/4.json` thành `11` Track + `1` `CUBOID SHAPE` tại F15 cho `gid=13`), kéo `gid=6, 7` tới F18, bật `Occluded` cho `gid=17` ở F17–F20, cấp mới `gid=18` (`Car` hatchback đen thứ 4 bên trái, F18–F24) và `gid=19` (`Pedestrian` vỉa hè phải cạnh biển trạm xe buýt H, F21–F24); thống nhất lớp/kích thước ổn định cho `gid=3, 4, 14–16`, lọc sạch khối thừa/trùng ở F16–F24 để `khac_biet_p2.csv` đạt `0` lỗi.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`
- Ghi nhận khác: `KIEM_CHEO.md`, `report/team/group_report.md`, `SO_ID.csv` (`gid=18, 19`), commit `9c995fc`, `1486f17`, `f3de165`.

## 5. Tự đánh giá và bài học rút ra

- Ở đoạn cuối (`15–24`), nhiều đối tượng từ đầu chuỗi đã đi ra ngoài khung nhìn camera nhưng vẫn còn điểm LiDAR phía sau/hai bên xe; nếu không đối chiếu ảnh camera từng frame rất dễ gán thừa khối ngoài vùng quy định và sinh nhiều lỗi ở frame gối `15`.
- Việc giữ ổn định một lớp duy nhất cho mỗi `gid` (như `Van` cho `gid=3` và `Car` cho `gid=17` khi hiện lại sau F20) là điều kiện bắt buộc để Track không bị vỡ hoặc báo lỗi `một gid có nhiều lớp` khi ghép toàn chuỗi.
