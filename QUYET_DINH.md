# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 0 | Môi trường | Máy leader đang có CVAT 2.83.1, đề yêu cầu 2.81.0; backup có mở được không? | Đã mở thử `cvat/d26_nhom_backup.zip` trên 2.83.1 thành công: task P1, 25 frame, đủ 5 lớp. Tiếp tục dùng 2.83.1 cho máy leader; thành viên có 2.81.0 vẫn dùng bình thường, định dạng `annotations.json` ghép được bằng `tools/ghep.py`. | entity-solo |
| 1 | Cả chuỗi, người 1 | Phase 1 yêu cầu Shape nhưng bản của người 1 lỡ vẽ ở chế độ Track; xử lý thế nào? | Tách riêng các frame thuộc khúc 0–3 thành 52 cuboid Shape cho `nop_bai/p1/1.json` và `goc/1.json`, giữ nguyên hình học; các frame ngoài khúc bị `tools/ghep.py` tự lọc. Task gốc vẫn giữ Track để tham chiếu Phase 2. | entity-solo |
| 2 | Frame 12–17, người 5 | `5.json` lấy từ nguồn nào? | `5.json` (khúc 12–17) tách từ bản Track cả chuỗi ở dòng 1, cùng nguồn với `1.json`; người 5 đã xóa 4 Track nằm ngoài ảnh. | letuananhcntt05-star |
