# Báo cáo cá nhân — Phạm Trung Thành - 2A202604050

## 1. Thông tin thành viên

- Họ tên: Phạm Trung Thành
- MSSV: 2A202604050
- GitHub: `ptt07042005` (email xem [TEAM.md](../../TEAM.md))
- STT trong nhóm (khớp `<số>.json`): 4
- Khúc phụ trách (frame): 9–12 (gối với STT 3 tại frame 9 và STT 5 tại frame 12)
- Vai trò trong nhóm: QC

## 2. Phần việc phụ trách

- Phase 1: gán cuboid khúc 9–12.
- Kiểm chéo theo phân công: STT 5 (12–17).
- Sổ phụ trách: `KIEM_CHEO.md`.
- Phase 2: gộp Track và điền `gid` cho khúc của mình (chưa có tệp nộp).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** repo chưa lưu bản gán độc lập của từng người, nên thành viên tự ghi phần mình đã làm:

...

- **Phase 1 (cuboid):** 57 khối trong khúc 9–12 (số khối từng frame 9/10/11/12: 14/15/14/14), gồm 35 `Pedestrian`, 14 `Car`, 4 `Cyclist`, 4 `Van`, lấy từ 19 Track. Có dùng thuộc tính: 14 khối `occlusion=1`, 10 khối `occlusion=2`, 7 khối `truncated=có`. Xe `Van` giữ một kích thước 4,60 × 1,88 × 1,98 m ở cả 4 frame.
- **Kiểm chéo & sửa lỗi:** Viết biên bản 15 dòng trong `KIEM_CHEO.md`: 8 dòng cho khúc của STT 5, 7 dòng cho các frame gối 3, 6, 9, 17. Lỗi nêu được gồm vật đã ra khỏi ảnh nhưng vẫn gán, xe SLK bị bỏ sót, kích thước phình và khối lệch cao độ. Cả 15 dòng đang ở trạng thái "Chưa" sửa.
- **Phase 2 (tracking & `gid`):** chưa thực hiện; chưa có `nop_bai/p2/4.json` và `SO_ID.csv` chưa có dòng nào. Cập nhật mục này sau khi làm xong.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`
- Bản nộp Phase 1: `nop_bai/p1/4.json` (hiện giống hệt bản gốc, chưa sửa sau kiểm chéo)
- Commit: `33ebc84` (cuboid), `3085ddb` (kiểm chéo)
- Sổ liên quan: `QUYET_DINH.md`, `KIEM_CHEO.md`, `KIEM_HUONG.md`

## 5. Tự đánh giá và bài học rút ra

...
