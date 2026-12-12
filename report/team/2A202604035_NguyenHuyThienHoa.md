# Báo cáo cá nhân — Nguyễn Huy Thiên Hòa - 2A202604035

## 1. Thông tin thành viên

- Họ tên: Nguyễn Huy Thiên Hòa
- MSSV: 2A202604035
- GitHub: `HoaNguyen1903` (email xem [TEAM.md](../../TEAM.md))
- STT trong nhóm (khớp `<số>.json`): 3
- Khúc phụ trách (frame): 6–9 (gối với STT 2 tại frame 6 và STT 4 tại frame 9)
- Vai trò trong nhóm: Giữ sổ ID

## 2. Phần việc phụ trách

- Phase 1: gán cuboid khúc 6–9 (`nop_bai/p1/3.json`, `nop_bai/p1/goc/3.json`).
- Kiểm chéo theo phân công: STT 4 (9–12).
- Sổ phụ trách: `SO_ID.csv`.
- Phase 2: gộp Track và điền `gid` cho khúc 6–9 (`nop_bai/p2/3.json`, `nop_bai/p2/goc/3.json`).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tự gán thử trên task `P1` ở CVAT để làm quen thao tác 3 hình chiếu và đối chiếu với chuẩn của nhóm (số lượng vật, lớp `Car`/`Van`/`Pedestrian`/`Cyclist`, kích thước và hướng) trước khi vào gán khúc 6–9.
- **Phase 1 (cuboid):** 56 khối, mỗi frame 14 khối, gồm 36 `Pedestrian`, 12 `Car`, 4 `Cyclist`, 4 `Van`, lấy từ 14 Track. Có dùng thuộc tính: 10 khối `occlusion=1`, 3 khối `occlusion=2`.
- **Kiểm chéo & sửa lỗi:** Frame gối 6 có 12 dòng bất đồng với STT 2, frame gối 9 có 16 dòng với STT 4 (chủ yếu khác lớp xe VW xanh `Car`/`Van`, xe buýt trắng và lệch kích thước ở một số `Pedestrian`). Đã giữ nguyên bản gốc `nop_bai/p1/goc/3.json` theo quy định sau mốc `Phase 1`.
- **Phase 2 (tracking & `gid`):** Mở task `P2` từ `nhom_p1.zip`, gộp toàn bộ 15 vật trong khúc 6–9 thành 15 `CUBOID TRACK` xuyên suốt `[6, 7, 8, 9]` (không còn Shape lẻ), gán `gid` liên tiếp `1–15`, xuất `nop_bai/p2/3.json` và bản gốc `nop_bai/p2/goc/3.json`. Đồng thời khởi tạo bảng `gid` `1–15` vào `SO_ID.csv` cho các thành viên khác đối chiếu theo khúc của mình.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản nộp cá nhân: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Commit Phase 1: `d8c6dfa`
- Sổ phụ trách & liên quan: `SO_ID.csv`, `QUYET_DINH.md`, `KIEM_CHEO.md`, `KIEM_HUONG.md`

## 5. Tự đánh giá và bài học rút ra

- Nắm rõ quy trình gán cuboid 3D trên 3 hình chiếu (Top, Side, Front) kết hợp ảnh camera và cách dùng chế độ Merge (`M`) để nối Shape thành Track.
- Rút kinh nghiệm cần thống nhất kỹ lớp xe đặc thù (như `Van` vs `Car`) và kích thước ở frame gối ngay từ bước hiệu chỉnh để giảm sai lệch khi ghép nhóm, cũng như thống nhất bảng `gid` sớm để mọi thành viên điền đồng bộ ở Phase 2.
