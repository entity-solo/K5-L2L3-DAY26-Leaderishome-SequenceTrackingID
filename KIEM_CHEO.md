# Biên bản kiểm chéo

Người phụ trách tổng hợp QC: **STT 4 — Phạm Trung Thành (`ptt07042005`)**.
Kiểm chéo vòng tròn: `1 → 2`, `2 → 3`, `3 → 4`, `4 → 5`, `5 → 6`, `6 → 1`.

- **Kết quả ghép thử Phase 1 lần 1 (`tools/ghep.py`, 6 tệp `1.json`..`6.json`):** `352` khối, **`48` dòng bất đồng** (`1–2`: 4 · `2–3`: 12 · `3–4`: 16 · `4–5`: 12 · `5–6`: 4; `0` lỗi hướng > 15°).

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| 1 | 4 → 5 | 13–17 | `Pedestrian` phải gần (`x≈16,9..17,3, y≈−4,9`) | Đã ra khỏi mép phải ảnh camera `rgb` từ frame 13 nhưng vẫn gán cuboid ở frame 13–17 | Chưa |
| 1 | 4 → 5 | 14–17 | `Car` xanh lá đỗ trái (`x≈15,5, y≈6,3`) và `Cyclist` (`x≈14..11,6, y≈4,1`) | Đã ra khỏi mép trái ảnh camera `rgb` từ frame 14 nhưng vẫn gán cuboid ở frame 14–17 | Chưa |
| 1 | 4 → 5 | 16–17 | `Pedestrian` áo trắng xa bên phải (`x≈23,6, y≈−8,5`) | Đã ra khỏi mép phải ảnh camera `rgb` từ frame 16 nhưng vẫn gán cuboid ở frame 16–17 | Chưa |
| 1 | 4 → 5 | 12–15 | `Car` Mercedes SLK đen đỗ trái (`x≈31,8, y≈6,3`) | Thấy rõ trong ảnh camera và có 65–100+ điểm LiDAR nhưng bị bỏ sót hoàn toàn | Chưa |
| 1 | 4 → 5 | 12 | 2 `Pedestrian` xa vỉa hè trái (`x≈45,5..46,4, y≈8,6..9,3`) | Thấy trong camera, cách 36,5–37,5 m (≤ 40 m), 10–15 điểm LiDAR nhưng chưa gán (cần thống nhất nhóm ở frame gối 12) | Chưa |
| 1 | 4 → 5 | 12 | 7 `Pedestrian`, `Van` (`x=30,4`), `Cyclist` (`x=17,3`) | Kích thước phình lệch > 15% tại frame gối 12: người đi bộ dài `0,90 m` (chuẩn `0,60–0,72 m`), `Van` rộng `2,19 m` (ăn gương, chuẩn `1,88 m`), `Cyclist` dài `2,18 m` (chuẩn `1,82 m`) | Chưa |
| 1 | 4 → 5 | 12–17 | Toàn bộ 66 cuboid khúc 12–17 | Thuộc tính `occlusion` và `truncated` để mặc định `0` / `không` 100% (chưa đánh dấu `truncated=có` ở mép ảnh frame 12, 13, 15 và các vật bị che) | Chưa |
| 1 | 4 → 5 | 15–17 | `Car`/`Pedestrian` (f15–16) và 2 `Pedestrian` vỉa hè trái (f17) | Lệch cao độ đáy so với mặt nền cục bộ: lún `−18..−22 cm` (f15–16), lơ lửng `+33..+42 cm` (f17) | Chưa |
| 1 | 1 → 2 (gối) | 3 | 4 `Pedestrian` (`x=−7,7..−18,0, y=−4,3..−5,5`) | Gán thừa 4 người nằm sau lưng xe ghi hình (ngoài vùng nhìn ảnh camera `rgb`) | Chưa |
| 1 | 2 → 3 / 4 → 3 (gối) | 6, 9 | Xe buýt trắng (`x=30,3 / 32,9, y=0,3`) | Chỉ người 3 gán xe buýt thành `Van`; 4 thành viên còn lại (1, 2, 4, 5) đều không gán vì không thuộc 5 lớp guideline | Đã sửa ở P2 (`p2/3.json` đã bỏ xe buýt) |
| 1 | 2 → 3 / 4 → 3 (gối) | 6, 9 | Xe VW xanh dương (`x=35,8 / 33,0, y=3,5`) | Người 3 gán nhầm lớp `Car` (và rộng `2,22 m`), cần đổi về `Van` (~`1,88 m`) cho khớp nhóm | Đã sửa ở P2 (`p2/3.json` đổi về `Van`, `gid=15`) |
| 1 | 2 → 3 / 4 → 3 (gối) | 6, 9 | 2 `Pedestrian` vỉa hè trái (`x≈22,5..23,2, y≈8,0..8,6`) và `Car` SLK (`x=31,8, y=6,3`), `Car` 4 (`x=40,0, y=6,5`) | Bị bỏ sót trong bản người 3 tại frame 6 và 9 dù thấy trong camera và có ≥ 10 điểm LiDAR | Đã sửa một phần ở P2 (`p2/3.json` bổ sung 2 `Pedestrian` `gid=12, 13`) |
| 1 | 4 → 3 (gối) | 9 | 3 `Pedestrian` bên phải (`y=−6,7; −7,4; −8,3`) và `Pedestrian` (`22,0, −9,1`) | 3 người đầu đã ra khỏi mép phải ảnh camera `rgb` ở frame 9; người thứ 4 bị thân cây che chỉ còn 3 điểm LiDAR (< 10 điểm) | Chưa |
| 1 | 2 → 3 / 4 → 3 (gối) | 6, 9 | Nhiều `Pedestrian`, `Cyclist`, `Car` (`23,8, 6,1`) | Lệch kích thước > 15% tại frame gối 6 (8 vật) và frame gối 9 (5 vật), xem chi tiết số đo trong `KIEM_HUONG.md` | Chưa |
| 1 | 5 → 6 (gối) | 17 | 4 `Pedestrian` (`x≈16,5..17,0, y=−5,4..−7,7`) | Chỉ người 6 gán; cả 4 người này đã đi ra ngoài mép phải ảnh camera `rgb` trước frame 17 | Chưa |
| 2 | 4 → 3 (gối P2) | 9 | Toàn bộ 15 vật nối từ `p2/3.json` sang `p2/4.json` (`gid 1–15`) | Đối chiếu ghép `--track` giữa `p2/3.json` và `p2/4.json`: đồng bộ 100% lớp và `gid 1–15` (0 lỗi `khác gid`, 0 lỗi `khác lớp`, 0 lỗi `lệch kích thước > 15%`), đặt `Occluded` cho `gid 6` ở frame 9 khi bị thân cây che LiDAR | Đã đạt (0 lỗi) |
| 2 | 4 → 5 (gối P2) | 12 | 11 vật chung (`gid 1, 6–15`) và 3 vật mới (`gid 16, 18, 19`) | Đã cập nhật `gid 16–19` vào `SO_ID.csv` và chuẩn hóa kích thước xe (`Car`/`Van`/`Cyclist`) khớp dưới 15%; chờ STT 5 push `p2/5.json` để rà lại 6 người đi bộ và kiểm chéo vòng cuối | Chờ `p2/5.json` |
