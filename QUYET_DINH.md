# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 0 | Môi trường | Máy leader đang có CVAT 2.83.1, đề yêu cầu 2.81.0; backup có mở được không? | Đã mở thử `cvat/d26_nhom_backup.zip` trên 2.83.1 thành công: task P1, 25 frame, đủ 5 lớp. Tiếp tục dùng 2.83.1 cho máy leader; thành viên có 2.81.0 vẫn dùng bình thường, định dạng `annotations.json` ghép được bằng `tools/ghep.py`. | entity-solo |
