# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: Leaderishome
- Số thành viên: 6 người, phụ trách 6 khúc. Cuboid Phase 1 của STT 6 (`YuSh1nafk`) do STT 1 (`entity-solo`) làm hộ.
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

- **Chia khúc:** theo phương án 6 người, gối nhau tại frame 3, 6, 9, 12, 17. Bản ghép lấy frame gối theo người đứng trước.
- **Hiệu chỉnh frame 0 và 12:** `QUYET_DINH.md` dòng 4 chốt frame 0 theo bản STT 1 (15 vật: 11 `Pedestrian`, 2 `Car`, 1 `Cyclist`, 1 `Van`) và frame 12 theo bản STT 4 (14 vật). Repo không lưu bản gán độc lập của từng người, nên không tính được số bất đồng ban đầu của bước này. Riêng cặp STT 4–5 còn 12 dòng bất đồng tại frame 12.
- **Nguồn dữ liệu:** `1.json`, `5.json`, `6.json` lấy từ một bản Track cả chuỗi (`QUYET_DINH.md` dòng 1–3). So hình học, 57/60, 65/66 và 113/122 khối của ba tệp này trùng với `2.json`. Vì vậy mức khớp cao ở các cặp 1–2 và 5–6 không chứng minh hai người gán độc lập mà ra giống nhau.
- **Kiểm chéo:** biên bản đầy đủ mới có lượt 4 → 5. Các cặp khác mới được đối chiếu ở frame gối. Cả 15 dòng trong `KIEM_CHEO.md` chưa sửa.

## 3. Số liệu bất đồng trước và sau xử lý

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 48 | 48 (chưa xử lý) | Chỉ một người gán (24 dòng) |
| Phase 2 (`khac_biet_p2.csv`) | ... | ... | ... |

Chi tiết Phase 1 theo cặp:

| Cặp | Frame gối | Chỉ một người gán | Lệch kích thước > 15% | Khác lớp | Lệch hướng > 15° | Tổng |
|---|---:|---:|---:|---:|---:|---:|
| 1–2 | 3 | 4 | 0 | 0 | 0 | 4 |
| 2–3 | 6 | 3 | 8 | 1 | 0 | 12 |
| 3–4 | 9 | 10 | 5 | 1 | 0 | 16 |
| 4–5 | 12 | 3 | 9 | 0 | 0 | 12 |
| 5–6 | 17 | 4 | 0 | 0 | 0 | 4 |
| **Tổng** | | **24** | **22** | **2** | **0** | **48** |

Bản ghép `nop_bai/p1/nhom.json` có 352 khối trên đủ 25 frame: 235 `Pedestrian`, 67 `Car`, 25 `Cyclist`, 25 `Van`, không có `Truck`.

## 4. Ba ca khó nhất

1. **Xe VW xanh, frame 6–10 (x từ 35,8 xuống 32,2; y ≈ 3,5).** STT 3 gán `Car`, các bạn khác gán `Van`. QC đề nghị đổi về `Van`. Chưa sửa, nên trong bản ghép xe là `Van` ở frame 0–6, `Car` ở frame 7–9, rồi lại `Van` từ frame 10. Nếu giữ nguyên, Phase 2 sẽ báo lỗi "một gid có nhiều lớp".
2. **Xe buýt trắng, frame 6–9 (x từ 30,3 đến 32,9; y ≈ 0,3).** Chỉ STT 3 gán, với lớp `Van` và kích thước khoảng 6,1 × 2,7 × 2,7 m. QC cho rằng xe buýt không thuộc 5 lớp. Guideline không nhắc tới xe buýt lớn, chỉ xếp minibus cỡ nhỏ vào `Van`. Nhóm chưa chốt trong `QUYET_DINH.md`; bản ghép còn 3 khối ở frame 7–9.
3. **Nhóm `Pedestrian` bên phải đã ra khỏi ảnh, frame 9 và 13–24.** QC ghi nhận người ở mép phải vẫn được gán sau khi rời ảnh camera. Tại frame 17, 4 người (x ≈ 16,5–17,0) chỉ có ở `6.json` và tiếp tục được gán ở frame 18–24. Guideline yêu cầu vật phải thấy trong ảnh camera, nên nhóm cần mở lại từng frame trên CVAT để quyết định.

## 5. Tổng hợp đóng góp

| STT | Thành viên | Khúc | Khối trong khúc | Đóng góp khác có trong repo |
|---:|---|---|---:|---|
| 1 | Nguyễn Thế Tùng | 0–3 | 60 | Phân công, bộ sổ, ghép Phase 1 |
| 2 | Nguyễn Minh Đức | 3–6 | 64 | |
| 3 | Nguyễn Huy Thiên Hòa | 6–9 | 56 | |
| 4 | Phạm Trung Thành | 9–12 | 57 | `KIEM_CHEO.md` |
| 5 | Lê Tuấn Anh | 12–17 | 66 | `KIEM_HUONG.md` |
| 6 | Hoàng Duy Vương | 17–24 | 122 (do Nguyễn Thế Tùng làm hộ) | Báo cáo nhóm |

Tổng theo khúc là 425 khối; bản ghép còn 352 vì mỗi frame gối chỉ giữ một bản. Chi tiết nằm trong [TEAM.md](../../TEAM.md) và báo cáo cá nhân.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

- Ghi rõ xe buýt có được gán không và thuộc lớp nào.
- Chốt kích thước chuẩn cho từng vật ngay sau bước hiệu chỉnh. Ví dụ `Van` hiện rộng từ 1,88 m đến 2,26 m tùy người gán.
- Quy định frame cuối của vật khi ra khỏi mép ảnh, và bắt buộc đặt `occlusion`, `truncated`. Hiện `1.json`, `2.json`, `5.json` để mặc định toàn bộ.
- Lưu bản gán độc lập frame 0 và 12 của từng người để có số liệu trước hiệu chỉnh.
- Sửa lỗi kiểm chéo rồi ghép lại trước khi commit `Phase 1`.
