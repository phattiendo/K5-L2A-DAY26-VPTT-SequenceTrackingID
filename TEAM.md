# Team

## Thông tin nhóm

- Tên nhóm: **VPTT**
- Lớp / Level: **K5 · L2A**
- Repo nhóm: `K5-L2A-DAY26-VPTT-SequenceTrackingID` (`https://github.com/phattiendo/K5-L2A-DAY26-VPTT-SequenceTrackingID`)

## Thành viên

Số thứ tự (`STT`) trong bảng này khớp với tên tệp cá nhân `1.json`, `2.json`, `3.json`, `4.json` và khúc frame theo [PHOI_HOP.md](PHOI_HOP.md) (chia đều theo mật độ khối, 2 khúc kề nhau gối 1 frame).

| STT | Họ tên | MSSV | Email | Khúc (frame) | Vai trò |
| --: | ------ | ---- | ----- | ------------ | ------- |
|   1 | Võ Tiến Phát (`@phattiendo`) | `2A202603130` | `26ai.phatvt@vinuni.edu.vn` | 0–4 | Trưởng nhóm |
|   2 | Nguyễn Khánh Tùng (`@sfpcshch`) | `2A202603144` | `26ai.tungnk2@vinuni.edu.vn` | 4–9 | Giữ guideline |
|   3 | Đinh Thành Vinh (`@vdprogramm`) | `2A202603044` | `26ai.vinhdt2@vinuni.edu.vn` | 9–15 | Giữ sổ ID |
|   4 | Phạm Đức Thọ (`@thophamxt-bit`) | `2A202603182` | `26ai.thopd@vinuni.edu.vn` | 15–24 | QC (kiêm tổng hợp báo cáo nhóm & kiểm hướng/kích thước) |

## Phân công công bằng & quy trình phối hợp Day 26

### 1. Phần việc chung bắt buộc cho cả 4 thành viên (khối lượng ngang nhau)

1. **Chuẩn bị (phút 0–20):** Clone repo nhóm bằng HTTPS, mở CVAT `2.81.0` (`http://localhost:8080`), **Create from backup** từ `cvat/d26_nhom_backup.zip` và đổi tên task thành `P1`; đọc [GUIDELINE.md](GUIDELINE.md), [PHOI_HOP.md](PHOI_HOP.md), [HUONG_DAN.md](HUONG_DAN.md).
2. **Hiệu chỉnh (phút 20–40):** Cả 4 người gán độc lập **frame 0 và frame 12**, so số lượng vật/lớp/kích thước/hướng và cùng chốt vào `QUYET_DINH.md` trước khi tách khúc.
3. **Phase 1 — Cuboid (phút 40–130):** Gán chế độ **Shape** cho đúng khúc của mình (kể cả frame gối); xuất bản gốc vào `nop_bai/p1/goc/<STT>.json` *(tuyệt đối không sửa sau khi lưu)* và bản làm việc vào `nop_bai/p1/<STT>.json`. Tham gia kiểm chéo vòng tròn và tự sửa lỗi trong khúc của mình trước mốc push `Phase 1` (phút 130).
4. **Phase 2 — Tracking & `gid` (phút 140–225):** `git pull`, chạy lại lệnh ghép Phase 1 để tạo `nhom_p1.zip`, tạo task `P2`. Nối cuboid cùng vật thành **Track** (`M`), điền `gid` nối tiếp qua frame gối (kể cả vật chỉ xuất hiện 1 frame ở biên), kiểm bằng **Color by → Instance**. Xuất bản gốc vào `nop_bai/p2/goc/<STT>.json` và bản sửa vào `nop_bai/p2/<STT>.json`.
5. **Báo cáo & nộp LMS (phút 225–240):** Mỗi người viết 1 báo cáo cá nhân `report/team/MSSV_HoTen.md` (không dấu, không khoảng trắng), đóng góp ít nhất 1 ca khó / đề xuất guideline cho `report/team/group_report.md`, và **tự nộp link repo fork công khai lên LMS** bằng tài khoản cá nhân trước deadline.

### 2. Vòng kiểm chéo & đối khớp frame gối nhau

| Nội dung | Phân công |
| --- | --- |
| **Vòng kiểm chéo (Phase 1 & Phase 2)** | STT 1 (Phát) kiểm STT 2 (Tùng: `4–9`) · STT 2 (Tùng) kiểm STT 3 (Vinh: `9–15`) · STT 3 (Vinh) kiểm STT 4 (Thọ: `15–24`) · STT 4 (Thọ) kiểm STT 1 (Phát: `0–4`). Người kiểm ghi lỗi vào `KIEM_CHEO.md`, chủ khúc tự sửa và cập nhật trạng thái. |
| **Frame gối nhau** | Frame `4`: STT 1 ↔ STT 2 · Frame `9`: STT 2 ↔ STT 3 · Frame `15`: STT 3 ↔ STT 4. |
| **Thứ tự cấp `gid` (Phase 2)** | STT 1 cấp trước (`1, 2, 3...`) → STT 2 nhận `gid` tại frame `4` rồi cấp số mới → STT 3 nhận `gid` tại frame `9` rồi cấp số mới → STT 4 nhận `gid` tại frame `15` rồi cấp số mới. Mọi `gid` mới ghi ngay vào `SO_ID.csv`. |

### 3. Mốc thời gian nhóm

| Mốc | Thời gian | Đầu ra bắt buộc | Người chốt chính |
| --- | --- | --- | --- |
| **CP1** | Phút 0–20 | `TEAM.md`, `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md` ở gốc; 4 máy mở được task `P1` | STT 1 + cả nhóm |
| **CP2** | Phút 20–40 | Hiệu chỉnh xong frame `0` và `12`, ghi đủ quy ước vào `QUYET_DINH.md` | STT 2 + cả nhóm |
| **CP3** | Phút 40–130 | `nop_bai/p1/1..4.json`, `goc/1..4.json`, `nhom.json`; `kiem_tra.py --phase 1 --so-nguoi 4` đạt `0 lỗi`; push commit `Phase 1` & nộp Google Form Phase 1 | STT 1 (ghép & nộp form), STT 4 (soát kiểm chéo) |
| **CP4** | Phút 140–225 | `nop_bai/p2/1..4.json`, `goc/1..4.json`, `nhom.json`, `SO_ID.csv` đầy đủ, `khac_biet_p2.csv` sạch lỗi `gid` | STT 3 (soát `SO_ID.csv`), STT 1 (ghép `--track`) |
| **CP5** | Phút 225–240 | `report/team/group_report.md` + 4 báo cáo cá nhân; `kiem_tra.py --phase 2 --so-nguoi 4` đạt `0 lỗi`; push & 4/4 người tự nộp link lên LMS | STT 4 (tổng hợp báo cáo), cả 4 người tự nộp LMS |

## Cá nhân

Mỗi thành viên tạo báo cáo riêng trong thư mục `report/team/` theo quy tắc `MSSV_HoTen.md` (không dấu, không khoảng trắng):

- `report/team/2A202603130_VoTienPhat.md`
- `report/team/2A202603144_NguyenKhanhTung.md`
- `report/team/2A202603044_DinhThanhVinh.md`
- `report/team/2A202603182_PhamDucTho.md`

### Võ Tiến Phát-2A202603130

- **STT & khúc phụ trách:** STT `1` — frame `0–4` (gối frame `4` với STT `2`).
- **Vai trò & phần việc cụ thể:** **Trưởng nhóm** — dựng khung repo (`TEAM.md`, 3 sổ ở gốc), gán nhãn Phase 1 & Phase 2 khúc `0–4`, kiểm chéo khúc STT `2` (`4–9`), cấp loạt `gid` khởi đầu, chạy `tools/ghep.py` & `tools/kiem_tra.py` (Phase 1 & 2), cung cấp số liệu `khac_biet_p1.csv` / `khac_biet_p2.csv` cho báo cáo nhóm, push mốc `Phase 1` và điền Google Form Phase 1.
- **Bằng chứng:** `nop_bai/p1/goc/1.json`, `nop_bai/p1/1.json`, `nop_bai/p2/goc/1.json`, `nop_bai/p2/1.json`, `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`, `TEAM.md`, `report/team/2A202603130_VoTienPhat.md`.

### Nguyễn Khánh Tùng-2A202603144

- **STT & khúc phụ trách:** STT `2` — frame `4–9` (gối frame `4` với STT `1`, frame `9` với STT `3`).
- **Vai trò & phần việc cụ thể:** **Giữ guideline** — chủ trì chốt đồng thuận khi hiệu chỉnh frame `0` & `12` và các bất đồng về lớp/kích thước/hướng, quản lý `QUYET_DINH.md`, gán nhãn Phase 1 & Phase 2 khúc `4–9`, kiểm chéo khúc STT `3` (`9–15`), tổng hợp tóm tắt buổi hiệu chỉnh và đề xuất bổ sung guideline cho `report/team/group_report.md`.
- **Bằng chứng:** `nop_bai/p1/goc/2.json`, `nop_bai/p1/2.json`, `nop_bai/p2/goc/2.json`, `nop_bai/p2/2.json`, `QUYET_DINH.md`, `KIEM_CHEO.md`, `report/team/2A202603144_NguyenKhanhTung.md`.

### Đinh Thành Vinh-2A202603044

- **STT & khúc phụ trách:** STT `3` — frame `9–15` (gối frame `9` với STT `2`, frame `15` với STT `4`).
- **Vai trò & phần việc cụ thể:** **Giữ sổ ID** — quản lý và chuẩn hóa `SO_ID.csv` (`gid`, lớp, mô tả, frame đầu–cuối, người cấp), điều phối truyền `gid` qua các frame gối, gán nhãn Phase 1 & Phase 2 khúc `9–15`, kiểm chéo khúc STT `4` (`15–24`), rà soát lỗi `gid` trên `khac_biet_p2.csv` và kiểm tra trực quan `nhom_p2.zip` bằng **Color by → Instance**.
- **Bằng chứng:** `nop_bai/p1/goc/3.json`, `nop_bai/p1/3.json`, `nop_bai/p2/goc/3.json`, `nop_bai/p2/3.json`, `SO_ID.csv`, `KIEM_CHEO.md`, `report/team/2A202603044_DinhThanhVinh.md`.

### Phạm Đức Thọ-2A202603182

- **STT & khúc phụ trách:** STT `4` — frame `15–24` (gối frame `15` với STT `3`).
- **Vai trò & phần việc cụ thể:** **QC (kiêm báo cáo nhóm & kiểm hướng/kích thước)** — quản lý `KIEM_CHEO.md` và theo dõi trạng thái sửa lỗi của cả 4 thành viên, rà lệch kích thước (>15%) và hướng (>15°) tại 3 frame gối (`4`, `9`, `15`) cùng `khac_biet_p1.csv` / `khac_biet_p2.csv`, gán nhãn Phase 1 & Phase 2 khúc `15–24`, kiểm chéo khúc STT `1` (`0–4`), và tổng hợp `report/team/group_report.md` từ đóng góp của cả nhóm.
- **Bằng chứng:** `nop_bai/p1/goc/4.json`, `nop_bai/p1/4.json`, `nop_bai/p2/goc/4.json`, `nop_bai/p2/4.json`, `KIEM_CHEO.md`, `report/team/group_report.md`, `report/team/2A202603182_PhamDucTho.md`.
