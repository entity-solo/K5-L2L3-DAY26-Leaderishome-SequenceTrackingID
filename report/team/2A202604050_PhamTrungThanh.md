# Báo cáo cá nhân — Phạm Trung Thành - 2A202604050

## 1. Thông tin thành viên

- Họ tên: Phạm Trung Thành
- MSSV: 2A202604050
- GitHub: `ptt07042005` (email xem [TEAM.md](../../TEAM.md))
- STT trong nhóm (khớp `<số>.json`): 4
- Khúc phụ trách (frame): 9–12 (gối với STT 3 tại frame 9 và STT 5 tại frame 12)
- Vai trò trong nhóm: QC

## 2. Phần việc phụ trách

- Phase 1: gán cuboid khúc 9–12 (`nop_bai/p1/4.json`, `nop_bai/p1/goc/4.json`).
- Kiểm chéo theo phân công: kiểm trực tiếp khúc của STT 5 (frame 12–17) và tổng hợp đối chiếu 5 frame gối toàn nhóm.
- Sổ phụ trách: `KIEM_CHEO.md`.
- Phase 2: gộp Track, đặt `Occluded`/`Outside` và điền `gid` khớp `SO_ID.csv` cho khúc 9–12 (`nop_bai/p2/4.json`, `nop_bai/p2/goc/4.json`), đồng thời bổ sung `gid 16–19` cho 4 vật mới xuất hiện ở khúc 10–12 vào `SO_ID.csv`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tự gán độc lập frame 0 (17 vật) và frame 12 (14 vật) trên task `P1` trong CVAT 2.83.0 để rà chuẩn 5 lớp, phạm vi ≤ 40 m, ngưỡng ≥ 10 điểm LiDAR, cao độ mặt đường / vỉa hè trái / sân phải và hướng mũi khối `+X`. Đề xuất thống nhất bỏ xe buýt trắng giữa đường (không thuộc 5 lớp trong `GUIDELINE.md`) và phân biệt rõ xe VW xanh dương là `Van` thay vì `Car`.
- **Phase 1 (cuboid):** 57 khối trong khúc 9–12 (số khối từng frame 9/10/11/12: 14/15/14/14), gồm 35 `Pedestrian`, 14 `Car`, 4 `Cyclist`, 4 `Van`, lấy từ 19 Track đóng `Outside` gọn không rò sang ngoài khúc. Đã điền đủ thuộc tính: 14 khối `occlusion=1`, 10 khối `occlusion=2`, 7 khối `truncated=có`. Các xe giữ kích thước ổn định 0% trôi giữa các frame (`Van` 4,60 × 1,88 × 1,98 m, `Car_1` 3,62 × 1,62 × 1,43 m, `Car_2` 3,78 × 1,72 × 1,60 m, `Cyclist` 1,82 × 0,64 × 1,68 m).
- **Kiểm chéo & sửa lỗi:** Rà soát từng frame ảnh `rgb` và LiDAR của `nop_bai/p1/5.json` (khúc 12–17 của STT 5) cùng 5 frame gối `3, 6, 9, 12, 17` qua `tools/ghep.py`, lập biên bản 15 dòng lỗi cụ thể trong `KIEM_CHEO.md` (vật đã ra khỏi ảnh nhưng vẫn gán ở frame 13–17, bỏ sót xe SLK đen, nhầm lớp xe buýt và VW xanh, kích thước phình > 15% và lệch cao độ đáy). Cập nhật trạng thái các lỗi đã được STT 3 xử lý ở Phase 2 và ghi nhận kết quả đối chiếu Phase 2 tại frame gối 9 (0 lỗi ghép `--track`).
- **Phase 2 (tracking & `gid`):** Hoàn thiện `nop_bai/p2/4.json` và bản gốc `nop_bai/p2/goc/4.json` từ bản ghép `nop_bai/p1/nhom.json` cho khúc 9–12: gồm **14 `CUBOID TRACK`** (đóng `Outside` sạch tại frame 13) và **5 khối `CUBOID SHAPE` 1-frame có `gid`** (4 người chỉ hiện tại frame gối 9 `gid 2–5` và `Car_4` chỉ hiện tại frame 10 `gid 17`), tổng **58 cuboid** trên 4 frame (`9: 15`, `10: 15`, `11: 14`, `12: 14`) mang đủ **`gid 1–19`** (không thiếu, không trùng, không đa lớp). Xử lý đúng `Occluded` tại frame 9 cho `gid 6` (`Pedestrian` áo trắng xa bên phải bị thân cây che chỉ còn 3 điểm LiDAR), chuẩn hóa kích thước khớp dưới 15% với `nop_bai/p2/3.json` tại frame gối 9 (**ghép thử `tools/ghep.py --track` khung 6–12 đạt 19 Track, `0` lỗi**) và cập nhật bổ sung `gid 16–19` vào `SO_ID.csv`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`
- Bản nộp cá nhân: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`
- Commit: `33ebc84` (Phase 1 cuboid & `TEAM.md`), `3085ddb` (biên bản kiểm chéo `KIEM_CHEO.md`), và commit Phase 2 + báo cáo cá nhân
- Sổ liên quan: `KIEM_CHEO.md`, `SO_ID.csv`, `QUYET_DINH.md`, `KIEM_HUONG.md`, `TEAM.md`

## 5. Tự đánh giá và bài học rút ra

- **Tự đánh giá:** Hoàn thành đầy đủ đúng hạn cả Phase 1, Phase 2 (19 Track/`gid` sạch, ghép nối frame gối 9 với STT 3 đạt `0` lỗi, giữ nguyên tuyệt đối bản gốc `goc/`), vai trò QC (`KIEM_CHEO.md`) và báo cáo cá nhân đạt chuẩn `tools/kiem_tra.py`.
- **Bài học rút ra:**
  - Luôn đối chiếu đồng thời 3 hình chiếu LiDAR (`Top / Side / Front`) với ảnh camera `rgb` và ước lượng cao độ nền riêng cho lòng đường, vỉa hè trái và sân phải để tránh khối bị lún hoặc lơ lửng.
  - Cần chốt sớm các ca biên ở bước hiệu chỉnh (như xe buýt không thuộc 5 lớp, ngưỡng 40 m, kích thước chuẩn cho từng loại xe/người đi bộ) và sửa triệt để lỗi kiểm chéo trước khi chốt `Phase 1` để Phase 2 ghép nối trơn tru ngay từ lần đầu.
