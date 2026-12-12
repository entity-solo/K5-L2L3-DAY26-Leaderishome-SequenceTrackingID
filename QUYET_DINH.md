# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 0 | Môi trường | Máy leader đang có CVAT 2.83.1, đề yêu cầu 2.81.0; backup có mở được không? | Đã mở thử `cvat/d26_nhom_backup.zip` trên 2.83.1 thành công: task P1, 25 frame, đủ 5 lớp. Tiếp tục dùng 2.83.1 cho máy leader; thành viên có 2.81.0 vẫn dùng bình thường, định dạng `annotations.json` ghép được bằng `tools/ghep.py`. | entity-solo |
| 1 | Cả chuỗi, người 1 | Phase 1 yêu cầu Shape nhưng bản của người 1 lỡ vẽ ở chế độ Track; xử lý thế nào? | Tách riêng các frame thuộc khúc 0–3 thành 52 cuboid Shape cho `nop_bai/p1/1.json` và `goc/1.json`, giữ nguyên hình học; các frame ngoài khúc bị `tools/ghep.py` tự lọc. Task gốc vẫn giữ Track để tham chiếu Phase 2. | entity-solo |
| 2 | Frame 12–17, người 5 | `5.json` lấy từ nguồn nào? | `5.json` (khúc 12–17) tách từ bản Track cả chuỗi ở dòng 1, cùng nguồn với `1.json`; người 5 đã xóa 4 Track nằm ngoài ảnh. | letuananhcntt05-star |
| 3 | STT 6, frame 17–24 | `YuSh1nafk` không tham gia/push; xử lý thế nào để đủ 6 tệp? | `entity-solo` (STT 1) làm hộ annotation khúc 17–24 từ bản Track đầy đủ của mình: 122 cuboid, giữ `gid` trống. Ghi rõ trong `TEAM.md` và commit `70c6fef`; không mạo danh tác giả. | entity-solo |
| 4 | Frame 0 và 12, hiệu chỉnh | Chênh lệch số vật/lớp khi gán độc lập frame 0 và 12? | Frame 0 thuộc khúc STT 1: giữ bản `1.json`/`goc/1.json` 60 cuboid (15 vật/frame: 11 Pedestrian, 2 Car, 1 Cyclist, 1 Van), cập nhật từ bản export mới của chính người 1 tại commit `77758d3`. Frame 12 là gối STT 4–5: `ghep.py` lấy bản STT 4; bản STT 5 chỉ đối chiếu. Các lệch còn lại ghi trong `KIEM_CHEO.md` / `KIEM_HUONG.md`; không sửa `goc/` thêm. | entity-solo |
