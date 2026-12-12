# Báo cáo cá nhân — Nguyễn Minh Đức - 2A202604036

## 1. Thông tin thành viên

- Họ tên: Nguyễn Minh Đức
- MSSV: 2A202604036
- GitHub: `nmduc2504` (email xem [TEAM.md](../../TEAM.md))
- STT trong nhóm (khớp `<số>.json`): 2
- Khúc phụ trách (frame): 3–6 (gối với STT 1 tại frame 3 và STT 3 tại frame 6)
- Vai trò trong nhóm: Giữ guideline

## 2. Phần việc phụ trách

- Phase 1: gán cuboid khúc 3–6.
- Kiểm chéo theo phân công: STT 3 (6–9).
- Sổ phụ trách: `QUYET_DINH.md`.
- Phase 2: gộp Track và điền `gid` cho khúc của mình (chưa có tệp nộp).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** repo chưa lưu bản gán độc lập của từng người, nên thành viên tự ghi phần mình đã làm:

...

- **Phase 1 (cuboid):** 64 khối trong khúc 3–6 (số khối từng frame 3/4/5/6: 19/15/15/15), gồm 48 `Pedestrian`, 8 `Car`, 4 `Cyclist`, 4 `Van`. Tệp là bản 17 Track và 4 Shape phủ cả chuỗi; `tools/ghep.py` tự lọc 321 khối ngoài khúc. `occlusion`, `truncated`, `uncertain` đều để mặc định.
- **Kiểm chéo & sửa lỗi:** Frame gối 3 (với STT 1): 4 dòng bất đồng, đều là `Pedestrian` phía sau xe chỉ có ở bản này. Frame gối 6 (với STT 3): 12 dòng, gồm 8 lệch kích thước, 1 khác lớp và 3 vật chỉ một bên gán. Chưa sửa dòng nào.
- **Phase 2 (tracking & `gid`):** chưa thực hiện; chưa có `nop_bai/p2/2.json` và `SO_ID.csv` chưa có dòng nào. Cập nhật mục này sau khi làm xong.
- **Nguồn dữ liệu:** 57/60 khối của `1.json`, 65/66 khối của `5.json` và 113/122 khối của `6.json` trùng hình học với Track trong `2.json`. `QUYET_DINH.md` chưa ghi nguồn của `2.json`. Thành viên cần ghi rõ tại đây:

...

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`
- Bản nộp Phase 1: `nop_bai/p1/2.json` (hiện giống hệt bản gốc, chưa sửa sau kiểm chéo)
- Commit: `6ef9d2f`
- Sổ liên quan: `QUYET_DINH.md`, `KIEM_CHEO.md`, `KIEM_HUONG.md`

## 5. Tự đánh giá và bài học rút ra

...
