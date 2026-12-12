# Báo cáo cá nhân — Đinh Thành Vinh-2A202603044

## 1. Thông tin thành viên

- Họ tên: Đinh Thành Vinh
- MSSV: `2A202603044`
- Email: `26ai.vinhdt2@vinuni.edu.vn`
- STT trong nhóm (khớp `3.json`): `3`
- Khúc phụ trách (frame): `9–15` (gối frame `9` với STT `2` — Nguyễn Khánh Tùng, gối frame `15` với STT `4` — Phạm Đức Thọ)
- Vai trò trong nhóm: Giữ sổ ID (quản lý và chuẩn hóa `SO_ID.csv`, điều phối truyền `gid` qua các frame gối, kiểm chéo khúc STT `4` frame `15–24`)

## 2. Phần việc phụ trách

- Tham gia hiệu chỉnh frame `0` và `12`, thống nhất guideline 5 lớp cùng cả nhóm.
- Gán tay toàn bộ cuboid Phase 1 cho khúc `9–15` (`nop_bai/p1/goc/3.json` và cập nhật sửa lỗi vào `nop_bai/p1/3.json`).
- Kiểm chéo chi tiết toàn bộ khúc `15–24` của STT `4`, phát hiện và ghi nhận 7 lỗi cụ thể vào `KIEM_CHEO.md`.
- Quản lý sổ `SO_ID.csv` (`19` `gid`), thực hiện Phase 2 tracking cho khúc `9–15` (`nop_bai/p2/goc/3.json` và `nop_bai/p2/3.json`) và đối chiếu tính nhất quán `gid` xuyên suốt 25 frame.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tham gia đối chiếu độ khít khối 3D và hướng xe/người đi bộ ở frame `0` và `12`, thống nhất quy tắc loại vật rời khung hình camera.
- **Phase 1 (cuboid):** Nộp bản gốc `nop_bai/p1/goc/3.json` (`75` khối, `commit 9eb7513`), sau đó chủ động bổ sung xe `Van` trắng-đỏ trên F9–F15, sửa hướng `Cyclist` (`commit cfa5696`) và tinh chỉnh kích thước + tâm khối `Van` trắng-đỏ (`commit bb7932f`), đưa `nop_bai/p1/3.json` lên `82` khối.
- **Kiểm chéo & sửa lỗi:** Rà soát kỹ khúc `15–24` của STT `4` và lập 7 dòng kiểm chéo chi tiết trong `KIEM_CHEO.md`: phát hiện nhầm lớp `Car`/`Van` (xe VW xanh), nhầm `Truck`/`Van` (xe trắng-đỏ), nhầm `Van`/`Car` (`Car #3` F21–F24), box trùng `Car #2` F16, sót 2 `Pedestrian` F15–F16, và các vật đã rời khỏi ảnh camera từ F13–F14.
- **Phase 2 (tracking & `gid`):** Nối `13` Track và giữ `2` `CUBOID SHAPE` 1-frame có điền `gid` (`gid=9, 10` kết thúc đúng tại frame gối `9`) trong `nop_bai/p2/goc/3.json` và bản chuẩn hóa kích thước/tọa độ F10 `nop_bai/p2/3.json`; chuẩn hóa toàn bộ bảng `SO_ID.csv` (`19` dòng khớp 100% `gid`, `lop`, `frame_dau`, `frame_cuoi`, `nguoi_cap`, sửa lại cặp mô tả `gid=6, 7`) và kiểm tra `khac_biet_p2.csv` đạt `0` lỗi.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Ghi nhận khác: `SO_ID.csv`, `KIEM_CHEO.md` (7 dòng kiểm chéo `STT 3 → STT 4` + đối khớp Phase 2), commit `9eb7513`, `cfa5696`, `bb7932f`.

## 5. Tự đánh giá và bài học rút ra

- Ở khúc giữa (`9–15`), nhiều vật xuất hiện đúng 1 frame tại biên (`gid=9, 10` kết thúc tại F09); việc giữ đúng dạng `CUBOID SHAPE` kèm thuộc tính `gid` giúp `tools/ghep.py --track` nối mượt với Track của STT `2` mà không mất dữ liệu.
- Kiểm chéo sớm trên khúc `15–24` giúp phát hiện trước các lỗi sai lớp (`Truck`/`Van`) và trùng khối ở Phase 1, nhờ đó khi chuyển sang Phase 2 nhóm xử lý gọn toàn bộ lỗi `một gid có nhiều lớp` và `một gid cho hai khối`.
