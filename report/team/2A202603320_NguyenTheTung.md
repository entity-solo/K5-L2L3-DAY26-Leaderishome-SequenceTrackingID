# Báo cáo cá nhân — Nguyễn Thế Tùng - 2A202603320

## 1. Thông tin thành viên

- Họ tên: Nguyễn Thế Tùng
- MSSV: 2A202603320
- GitHub: `entity-solo` (email xem [TEAM.md](../../TEAM.md))
- STT trong nhóm (khớp `<số>.json`): 1 (và làm hộ cuboid Phase 1 cho STT 6)
- Khúc phụ trách (frame): 0–3; làm hộ STT 6 khúc 17–24 ở Phase 1 (gối với STT 2 tại frame 3 và STT 5 tại frame 17)
- Vai trò trong nhóm: Trưởng nhóm

## 2. Phần việc phụ trách

- Phase 1: gán cuboid khúc 0–3; làm hộ STT 6 khúc 17–24.
- Kiểm chéo theo phân công: STT 2 (3–6).
- Sổ phụ trách: `TEAM.md`, `nop_bai/*/nhom.json`.
- Phase 2: gộp Track và điền `gid` cho khúc của mình (chưa có tệp nộp).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** repo chưa lưu bản gán độc lập của từng người, nên thành viên tự ghi phần mình đã làm:

...

- **Phase 1 (cuboid):** Khúc 0–3: 60 khối, mỗi frame 15 khối, gồm 44 `Pedestrian`, 8 `Car`, 4 `Cyclist`, 4 `Van`; `1.json` đầu tiên có 52 khối (`2b303c1`), sau đó cả `1.json` và `goc/1.json` được thay bằng bản 60 khối (`77758d3`). Khúc 17–24 làm hộ: 122 khối, gồm 80 `Pedestrian`, 26 `Car`, 8 `Cyclist`, 8 `Van`. Theo `QUYET_DINH.md` dòng 1 và 3, cả hai khúc lấy từ bản Track đầy đủ của thành viên. Ghép 6 tệp thành `nop_bai/p1/nhom.json` gồm 352 khối.
- **Kiểm chéo & sửa lỗi:** Frame gối 3: 4 dòng bất đồng, 15 vật ghép cặp đều đạt kích thước và hướng. Frame gối 17: 4 `Pedestrian` chỉ có ở `6.json`, được QC ghi là đã ra khỏi mép phải ảnh; 4 người này còn được gán tiếp ở frame 18–24. Chưa sửa dòng nào.
- **Phase 2 (tracking & `gid`):** chưa thực hiện; chưa có `nop_bai/p2/1.json` và `SO_ID.csv` chưa có dòng nào. Cập nhật mục này sau khi làm xong.
- **Quy trình:** dựng khung nhóm, phân công và bộ sổ (`81bd5e2`); ghi 4 dòng (0, 1, 3, 4) của `QUYET_DINH.md`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p1/goc/6.json`
- Bản nộp Phase 1: `nop_bai/p1/1.json`, `nop_bai/p1/6.json` (hiện giống hệt bản gốc, chưa sửa sau kiểm chéo)
- Commit: `2b303c1`, `77758d3` (khúc 0–3), `70c6fef` (khúc 17–24), `1eebce2` (ghép Phase 1)
- Sổ liên quan: `QUYET_DINH.md`, `KIEM_CHEO.md`, `KIEM_HUONG.md`

## 5. Tự đánh giá và bài học rút ra

...
