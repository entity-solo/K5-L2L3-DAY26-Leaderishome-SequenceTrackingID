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
|   6 | `entity-solo` | Nguyễn Thế Tùng (làm hộ STT 6) | 2A202603320 | hanng2k3@gmail.com | 17–24 | Viết báo cáo |

Ghi chú:

- STT 6: slot gốc là `YuSh1nafk`; bạn ấy không tham gia/push. `entity-solo` (STT 1) đã làm hộ annotation khúc 17–24 và nhận STT 6 trong bảng này — commit `70c6fef`, ghi tại `QUYET_DINH.md`.
- STT 1 và STT 6 cùng là Nguyễn Thế Tùng; mỗi khúc vẫn có tệp riêng `1.json` và `6.json` để chấm điểm cá nhân.
- Không sửa `nop_bai/p1/goc/` sau khi đã chép bản gốc.

## Cá nhân

Mỗi thành viên tạo một báo cáo riêng trong `report/team/` với tên tệp là MSSV + họ tên không dấu, không khoảng trắng (ví dụ `20241234_NguyenVanAn.md`).

### Phạm Trung Thành-2A202604050

- **STT & khúc phụ trách:** STT 4 — Khúc frame 9–12 (gối frame 9 với STT 3, gối frame 12 với STT 5)
- **Vai trò & phần việc cụ thể:** QC — kiểm chéo khúc của STT 5 (frame 12–17), tổng hợp và theo dõi trạng thái sửa lỗi toàn nhóm trong `KIEM_CHEO.md`; gán cuboid Phase 1 và tracking/`gid` Phase 2 cho khúc 9–12.
- **Bằng chứng:** `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`, `nop_bai/p1/4.json`, `nop_bai/p2/4.json`, `KIEM_CHEO.md`.

### Nguyễn Thế Tùng-2A202603320

- **STT & khúc phụ trách:** STT 1 — Khúc frame 0–3 (gối frame 3); làm hộ STT 6 — Khúc frame 17–24 (gối frame 17).
- **Vai trò & phần việc cụ thể:** Trưởng nhóm — chạy `tools/ghep.py`, tạo `nop_bai/p1/nhom.json`, nộp form Phase 1; gán cuboid Phase 1 cho khúc 0–3 và làm hộ khúc 17–24; chuẩn bị merge Track và cấp `gid` đầu tiên ở Phase 2.
- **Bằng chứng:** `nop_bai/p1/goc/1.json`, `nop_bai/p1/1.json`, `nop_bai/p1/goc/6.json`, `nop_bai/p1/6.json`, `QUYET_DINH.md`, `nop_bai/p1/nhom.json`.
