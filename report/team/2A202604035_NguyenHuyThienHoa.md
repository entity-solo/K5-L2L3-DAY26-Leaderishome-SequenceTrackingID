# Báo cáo cá nhân — Nguyễn Huy Thiên Hòa - 2A202604035

## 1. Thông tin thành viên

- Họ tên: Nguyễn Huy Thiên Hòa
- MSSV: 2A202604035
- GitHub: `HoaNguyen1903` (email xem [TEAM.md](../../TEAM.md))
- STT trong nhóm (khớp `<số>.json`): 3
- Khúc phụ trách (frame): 6–9 (gối với STT 2 tại frame 6 và STT 4 tại frame 9)
- Vai trò trong nhóm: Giữ sổ ID

## 2. Phần việc phụ trách

- Phase 1: gán cuboid khúc 6–9.
- Kiểm chéo theo phân công: STT 4 (9–12).
- Sổ phụ trách: `SO_ID.csv`.
- Phase 2: gộp Track và điền `gid` cho khúc của mình (chưa có tệp nộp).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** repo chưa lưu bản gán độc lập của từng người, nên thành viên tự ghi phần mình đã làm:

...

- **Phase 1 (cuboid):** 56 khối, mỗi frame 14 khối, gồm 36 `Pedestrian`, 12 `Car`, 4 `Cyclist`, 4 `Van`, lấy từ 14 Track. Có dùng thuộc tính: 10 khối `occlusion=1`, 3 khối `occlusion=2`.
- **Kiểm chéo & sửa lỗi:** Frame gối 6 có 12 dòng bất đồng với STT 2, frame gối 9 có 16 dòng với STT 4. Hai điểm chính: xe buýt trắng được gán `Van` trong khi các bạn khác không gán, và xe VW xanh được gán `Car` trong khi các bạn khác gán `Van`. Chưa sửa dòng nào. `KIEM_CHEO.md` chưa có dòng kiểm khúc 9–12 (3 → 4).
- **Phase 2 (tracking & `gid`):** chưa thực hiện; chưa có `nop_bai/p2/3.json` và `SO_ID.csv` chưa có dòng nào. Cập nhật mục này sau khi làm xong.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`
- Bản nộp Phase 1: `nop_bai/p1/3.json` (hiện giống hệt bản gốc, chưa sửa sau kiểm chéo)
- Commit: `d8c6dfa`
- Sổ liên quan: `QUYET_DINH.md`, `KIEM_CHEO.md`, `KIEM_HUONG.md`

## 5. Tự đánh giá và bài học rút ra

...
