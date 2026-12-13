# Team

## Thông tin nhóm

- Tên nhóm: Leaderishome
- Lớp / Level: L2L3
- Repo nhóm: `K5-L2L3-DAY26-Leaderishome-SequenceTrackingID` (đã đặt theo mẫu trong `SUBMISSION.md`)

## Thành viên

STT trong bảng này khớp với tên tệp cá nhân `1.json`..`6.json` và khúc frame theo `PHOI_HOP.md`.
Các frame gối giữa hai người liền kề: **3, 6, 9, 12, 17**. Frame gối trong bản ghép lấy theo người đứng trước.

| STT | GitHub | Họ tên | MSSV | Email | Khúc (frame) | Vai trò |
| --: | ------ | ------ | ---- | ----- | ------------ | ------- |
|   1 | `entity-solo` | Nguyễn Thế Tùng | 2A202603320 | hanng2k3@gmail.com | 0–3 | Trưởng nhóm |
|   2 | `nmduc2504` | Nguyễn Minh Đức | 2A202604036 | duchv234@gmail.com | 3–6 | Giữ guideline |
|   3 | `HoaNguyen1903` | Nguyễn Huy Thiên Hòa | 2A202604035 | `169146101+HoaNguyen1903@users.noreply.github.com` | 6–9 | Giữ sổ ID |
|   4 | `ptt07042005` | Phạm Trung Thành | 2A202604050 | `353277330+ptt07042005@users.noreply.github.com` | 9–12 | QC |
|   5 | `letuananhcntt05-star` | Lê Tuấn Anh | 2A202604064 | `353279936+letuananhcntt05-star@users.noreply.github.com` | 12–17 | Kiểm hướng & kích thước |
|   6 | `YuSh1nafk` | Hoàng Duy Vương | 2A202603350 | duyvuong12333@gmail.com | 17–24 | Viết báo cáo |

Ghi chú:

- STT 6 do Hoàng Duy Vương (`YuSh1nafk`) đứng tên. Cuboid Phase 1 khúc 17–24 (`6.json`, `goc/6.json`) do `entity-solo` (STT 1) làm hộ — commit `70c6fef`, ghi tại `QUYET_DINH.md` dòng 3 và 5.
- Mỗi khúc có tệp riêng `1.json`..`6.json`; riêng `6.json` Phase 1 không phải bài gán của người đứng tên STT 6.
- Không sửa `nop_bai/p1/goc/` sau khi đã chép bản gốc.

## Cá nhân

Mỗi thành viên tạo một báo cáo riêng trong `report/team/` với tên tệp là MSSV + họ tên không dấu, không khoảng trắng (ví dụ `20241234_NguyenVanAn.md`).

### Phạm Trung Thành-2A202604050

- **STT & khúc phụ trách:** STT 4 — Khúc frame 9–12 (gối frame 9 với STT 3, gối frame 12 với STT 5)
- **Vai trò & phần việc cụ thể:** QC — kiểm chéo khúc của STT 5 (frame 12–17), tổng hợp và theo dõi trạng thái sửa lỗi toàn nhóm trong `KIEM_CHEO.md`; gán cuboid Phase 1 và tracking/`gid` Phase 2 cho khúc 9–12.
- **Bằng chứng:** `nop_bai/p1/goc/4.json`, `nop_bai/p1/4.json`, `nop_bai/p2/goc/4.json`, `nop_bai/p2/4.json`, `KIEM_CHEO.md`, `SO_ID.csv` (`gid 16–19`), `report/team/2A202604050_PhamTrungThanh.md`.

### Nguyễn Thế Tùng-2A202603320

- **STT & khúc phụ trách:** STT 1 — Khúc frame 0–3 (gối frame 3); làm hộ STT 6 — Khúc frame 17–24 (gối frame 17).
- **Vai trò & phần việc cụ thể:** Trưởng nhóm — chạy `tools/ghep.py`, tạo `nop_bai/p1/nhom.json`, nộp form Phase 1; gán cuboid Phase 1 cho khúc 0–3 và làm hộ khúc 17–24; chuẩn bị merge Track và cấp `gid` đầu tiên ở Phase 2.
- **Bằng chứng:** `nop_bai/p1/goc/1.json`, `nop_bai/p1/1.json`, `nop_bai/p1/goc/6.json`, `nop_bai/p1/6.json`, `QUYET_DINH.md`, `nop_bai/p1/nhom.json`.

### Nguyễn Minh Đức-2A202604036

- **STT & khúc phụ trách:** STT 2 — Khúc frame 3–6 (gối với STT 1 tại frame 3 và STT 3 tại frame 6).
- **Vai trò & phần việc cụ thể:** Giữ guideline — giữ `QUYET_DINH.md`; gán cuboid Phase 1 khúc 3–6; kiểm chéo STT 3 (6–9) theo phân công.
- **Bằng chứng:** `nop_bai/p1/goc/2.json`, `nop_bai/p1/2.json`, `QUYET_DINH.md`, commit `6ef9d2f`.

### Nguyễn Huy Thiên Hòa-2A202604035

- **STT & khúc phụ trách:** STT 3 — Khúc frame 6–9 (gối với STT 2 tại frame 6 và STT 4 tại frame 9).
- **Vai trò & phần việc cụ thể:** Giữ sổ ID — giữ `SO_ID.csv`; gán cuboid Phase 1 khúc 6–9; kiểm chéo STT 4 (9–12) theo phân công.
- **Bằng chứng:** `nop_bai/p1/goc/3.json`, `nop_bai/p1/3.json`, `SO_ID.csv`, commit `d8c6dfa`.

### Lê Tuấn Anh-2A202604064

- **STT & khúc phụ trách:** STT 5 — Khúc frame 12–17 (gối với STT 4 tại frame 12 và STT 6 tại frame 17).
- **Vai trò & phần việc cụ thể:** Kiểm hướng và kích thước — giữ `KIEM_HUONG.md`; gán cuboid Phase 1 khúc 12–17; kiểm chéo STT 6 (17–24) theo phân công.
- **Bằng chứng:** `nop_bai/p1/goc/5.json`, `nop_bai/p1/5.json`, `KIEM_HUONG.md`, commit `80c7052` (cuboid), `fc81ecd` (kiểm hướng và kích thước).

### Hoàng Duy Vương-2A202603350

- **STT & khúc phụ trách:** STT 6 — Khúc frame 17–24 (gối với STT 5 tại frame 17).
- **Vai trò & phần việc cụ thể:** Viết báo cáo — giữ `report/team/group_report.md`, rà soát sổ và công cụ tự kiểm; kiểm chéo STT 1 (0–3) theo phân công. Cuboid Phase 1 khúc 17–24 do `entity-solo` làm hộ.
- **Bằng chứng:** `report/team/group_report.md`.
