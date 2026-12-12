# Phân công nhóm 6 người — Day 26

Tài liệu này là bản vận hành nội bộ. Chuẩn chấm vẫn theo `GUIDELINE.md`, `PHOI_HOP.md`, `RUBRIC.md`.

## 1. Nguyên tắc chung

- Mỗi người chỉ sửa tệp của mình: `nop_bai/p1/<số>.json`, `nop_bai/p2/<số>.json`, báo cáo cá nhân.
- Bản trong `nop_bai/p1/goc/` và `nop_bai/p2/goc/` là **bản gốc**, chép ra một lần rồi **không sửa** (dùng chấm điểm cá nhân).
- Khúc kề nhau gối **1 frame**. Trong bản ghép, frame gối thuộc về **người đứng trước** (`tools/ghep.py` lấy theo người trước), người sau vẫn phải vẽ frame đó để đối chiếu và giữ `gid`.
- Một tệp dùng chung chỉ do **một người** viết để tránh conflict Git:
  - `TEAM.md`, `nop_bai/*/nhom.json`, lệnh ghép: người 1
  - `QUYET_DINH.md`: người 2
  - `SO_ID.csv`: người 3
  - `KIEM_CHEO.md`: người 4
  - `KIEM_HUONG.md` (theo dõi lệch hướng/kích thước): người 5
  - `report/team/group_report.md`: người 6
  - `report/team/<MSSV>_<HoTen>.md`: mỗi người tự viết
- Trước khi push: `git pull --rebase`, chỉ commit tệp của mình. Không commit `.zip` sinh ra, không commit dữ liệu giải nén từ CVAT.

## 2. Bảng phân công

| STT | GitHub | Khúc (frame) | Vai trò chính |
| --: | ------ | ------------ | ------------- |
| 1 | `entity-solo` | 0–3 | Trưởng nhóm |
| 2 | `nmduc2504` | 3–6 | Giữ guideline |
| 3 | `HoaNguyen1903` | 6–9 | Giữ sổ ID |
| 4 | `ptt07042005` | 9–12 | QC |
| 5 | `letuananhcntt05-star` | 12–17 | Kiểm hướng & kích thước |
| 6 | `YuSh1nafk` | 17–24 | Viết báo cáo |

> `YuSh1nafk` đang chờ accept lời mời collaborator. Nếu nhóm đổi STT/khúc, cập nhật cả bảng này và `TEAM.md`.

| STT | Khúc | Vai trò chính | Phase 1 | Phase 2 | Sổ / báo cáo phụ trách |
| --: | ---- | ------------- | ------- | ------- | ---------------------- |
| 1 | 0–3 | Trưởng nhóm | Vẽ frame 0–3 (gối 3) | Merge Track, cấp `gid` đầu tiên | `TEAM.md`, chạy `ghep.py`, `nop_bai/*/nhom.json`, nộp form Phase 1, push cuối |
| 2 | 3–6 | Giữ guideline | Vẽ frame 3–6 (gối 3, 6) | Merge Track, nhận `gid` từ người 1 | `QUYET_DINH.md`, chủ trì hiệu chỉnh frame 0 & 12, chốt ca khó |
| 3 | 6–9 | Giữ sổ ID | Vẽ frame 6–9 (gối 6, 9) | Merge Track, nhận `gid` từ người 2 | `SO_ID.csv`, điều phối cấp `gid`, audit trùng/thiếu |
| 4 | 9–12 | QC | Vẽ frame 9–12 (gối 9, 12) | Merge Track, nhận `gid` từ người 3 | `KIEM_CHEO.md`, tổ chức kiểm chéo vòng tròn, xác nhận đã sửa |
| 5 | 12–17 | Kiểm hướng & kích thước | Vẽ frame 12–17 (gối 12, 17) | Merge Track, nhận `gid` từ người 4 | `KIEM_HUONG.md`, rà 5 frame gối và `khac_biet_p1.csv` / `khac_biet_p2.csv` |
| 6 | 17–24 | Viết báo cáo | Vẽ frame 17–24 (gối 17) | Merge Track, nhận `gid` từ người 5 | `report/team/group_report.md`, thu báo cáo cá nhân, tổng hợp số liệu |

**Kiểm chéo vòng tròn:** 1 kiểm 2, 2 kiểm 3, 3 kiểm 4, 4 kiểm 5, 5 kiểm 6, 6 kiểm 1.
Mỗi người ghi phát hiện của mình vào `KIEM_CHEO.md` (qua người 4 tổng hợp), chủ khúc tự sửa bản ngoài `goc/`.

## 3. Timeline 240 phút

| Phút | Việc | Ai làm chính | Sản phẩm |
|---|---|---|---|
| 0–20 | Đổi tên repo đúng mẫu, để public, mời collaborator; chép 3 sổ ra gốc; điền `TEAM.md`; mỗi người tạo task `P1` từ `cvat/d26_nhom_backup.zip` | Người 1 | `TEAM.md`, 3 sổ ở gốc, task `P1` trên máy từng người |
| 20–40 | Cả nhóm gán độc lập frame 0 và frame 12; so số vật, lớp, kích thước, hướng; chốt quy ước | Người 2 chủ trì | `QUYET_DINH.md` có ít nhất 5 dòng |
| 40–105 | Vẽ cuboid khúc của mình, gồm cả hai frame gối; `Ctrl+S` thường xuyên | Cả nhóm | Task `P1` cá nhân hoàn chỉnh |
| 105–110 | Backup Task, lấy `annotations.json` → `nop_bai/p1/<số>.json`; chép nguyên bản sang `goc/<số>.json` | Cả nhóm | 6 tệp + 6 bản gốc |
| 110–120 | Kiểm chéo vòng tròn, ghi lỗi và trạng thái; chủ khúc sửa và xuất lại bản ngoài `goc/` | Người 4 điều phối | `KIEM_CHEO.md` |
| 120–125 | Chạy `ghep.py`, xử lý từng dòng `khac_biet_p1.csv`, ghép lại | Người 1 + chủ khúc liên quan | `nhom_p1.zip`, `nhom_p1.json`, `khac_biet_p1.csv` sạch |
| 125–130 | `kiem_tra.py --phase 1 --so-nguoi 6`; commit `Phase 1`; push; nộp form | Người 1 | Commit `Phase 1` + form |
| 130–140 | Nghỉ | | |
| 140–150 | `git pull`; mỗi người chạy lại lệnh ghép P1 để tạo `nhom_p1.zip`; Create from backup → task `P2` | Người 1 hướng dẫn | Task `P2` trên máy từng người |
| 150–170 | Họp cấp `gid`: mở bản ghép P1, đi từ frame 0 → 24, mỗi vật một `gid`; người 3 ghi `SO_ID.csv`; người 2 ghi ca khó vào `QUYET_DINH.md`. Trong lúc họp, người không tham gia có thể merge Track trước | Người 3 điều phối, người 2 chốt | `SO_ID.csv` đầy đủ, push để cả nhóm pull |
| 170–195 | Merge Track từng vật trong khúc; điền `gid` theo `SO_ID.csv`; đặt `Occluded (Q)` / `Outside (O)`; bật **Color by → Instance** tự rà | Cả nhóm | Task `P2` cá nhân |
| 195–200 | Backup Task → `nop_bai/p2/<số>.json`; chép nguyên bản sang `p2/goc/<số>.json` | Cả nhóm | 6 tệp + 6 bản gốc P2 |
| 200–215 | Ghép `--track`, xử lý `khac_biet_p2.csv`, ghép lại; mở `nhom_p2.zip` kiểm các frame nối | Người 1 + người 4/5 rà | `nhom_p2.zip`, `nhom_p2.json` |
| 215–225 | Chép `nhom_p2.json` → `nop_bai/p2/nhom.json`; `kiem_tra.py --phase 2 --so-nguoi 6`; hoàn thiện `KIEM_CHEO.md`, `SO_ID.csv`, báo cáo | Người 4/6 + cả nhóm | Bộ hồ sơ đủ |
| 225–235 | Commit, push; mở link repo ở cửa sổ ẩn danh; rà checklist `SUBMISSION.md` | Người 1 | Repo công khai đầy đủ |
| 235–240 | **Từng người** tự nộp link repo trên LMS | Cả nhóm | Xác nhận nộp |

## 4. Quy trình cấp `gid` (Phase 2)

1. Người 3 mở bản ghép P1, đi theo thứ tự frame 0 → 24. Vật xuất hiện lần đầu ở đâu thì cấp số tiếp theo ở đó, bắt đầu từ `1`, không số 0 đầu, không bỏ cách số.
2. Người 1 cấp các `gid` đầu tiên cho khúc 0–3. Người 2 nhận `gid` của vật có mặt ở frame gối 3 rồi mới cấp số mới cho vật chỉ xuất hiện từ frame 4 trở đi. Lặp lại với người 3, 4, 5, 6.
3. Mỗi dòng `SO_ID.csv` ghi: `gid,lop,mo_ta,frame_dau,frame_cuoi,nguoi_cap`. Cột `nguoi_cap` là người sở hữu khúc nơi vật xuất hiện đầu tiên, không phải người gõ tệp.
4. Vật bị che hẳn rồi hiện lại: nếu chắc chắn là vật cũ thì **giữ nguyên `gid`**, đặt `Q` cho các frame nội suy; nếu không chắc thì cấp `gid` mới và ghi một dòng vào `QUYET_DINH.md`.
5. Vật chỉ xuất hiện 1 frame: giữ `CUBOID SHAPE`, vẫn điền `gid` trong `DETAILS` để `ghep.py` nối với Track của người kề bên.
6. Người 3 audit trước 195: không trùng `gid`, không thiếu `gid`, một `gid` chỉ thuộc một vật và một lớp, `SO_ID.csv` khớp `nhom.json` cuối.
7. **Không dùng ID tự đánh của CVAT làm `gid`** — ID đó mỗi máy một khác.

## 5. Mốc kiểm tra nhanh từng người

### Phase 1 — trước 110 phút

- [ ] Đã vẽ đủ vật trong khúc, gồm cả frame gối hai đầu.
- [ ] Đúng 5 lớp, không thừa khối ma, không gán bóng phản chiếu / vật quá 40 m / dưới 10 điểm.
- [ ] Khối ôm sát thân, đáy chạm mặt đường, mũi khối đúng hướng.
- [ ] Đã điền `occlusion`, `truncated`, `uncertain`; để trống `gid`.
- [ ] Đã xuất `nop_bai/p1/<số>.json` và chép `goc/<số>.json` trước khi sửa kiểm chéo.

### Phase 2 — trước 195 phút

- [ ] Vật xuất hiện từ 2 frame đã thành **một Track** duy nhất (bảng Objects hiện `CUBOID TRACK`).
- [ ] `gid` khớp `SO_ID.csv`; vật 1 frame vẫn có `gid`.
- [ ] Frame bị che hẳn đặt `Q`; frame ra khỏi vùng gán đặt `O`; không xóa khối.
- [ ] Kích thước và lớp không đổi theo Track.
- [ ] Đã bật **Color by → Instance** tua hết khúc, không thấy đổi màu bất thường.
- [ ] Đã xuất `nop_bai/p2/<số>.json` và chép `goc/<số>.json`.

## 6. Lệnh ghép và tự kiểm (6 người)

Windows PowerShell / CMD, chạy tại thư mục gốc repo:

```powershell
# Phase 1
python tools/ghep.py nop_bai/p1/1.json nop_bai/p1/2.json nop_bai/p1/3.json nop_bai/p1/4.json nop_bai/p1/5.json nop_bai/p1/6.json --goc cvat/d26_nhom_backup.zip --ra nhom_p1.zip --bao-cao khac_biet_p1.csv

# Phase 2
python tools/ghep.py nop_bai/p2/1.json nop_bai/p2/2.json nop_bai/p2/3.json nop_bai/p2/4.json nop_bai/p2/5.json nop_bai/p2/6.json --goc cvat/d26_nhom_backup.zip --ra nhom_p2.zip --bao-cao khac_biet_p2.csv --track

# Tự kiểm
python tools/kiem_tra.py --phase 1 --so-nguoi 6
python tools/kiem_tra.py --phase 2 --so-nguoi 6
```

Sau khi ghép: chép `nhom_p1.json` → `nop_bai/p1/nhom.json`, `nhom_p2.json` → `nop_bai/p2/nhom.json` (đúng tên, không để `nhom_p1.json` / `nhom_p2.json` trong `nop_bai/`).

## 7. Phương án dự phòng

- **Một người vắng cả buổi:** báo Coach ngay trong 20 phút đầu, chuyển sang phương án **5 người** (bảng chia khúc 5 người trong `PHOI_HOP.md`) và chạy `--so-nguoi 5`; không để `6.json` rỗng.
- **Một người vắng tạm thời:** người kề bên giữ khúc hộ, nhưng phải ghi rõ trong `TEAM.md` / báo cáo nhóm; người vắng vẫn phải tự nộp link LMS.
- **CVAT bản khác 2.81.0:** thử mở backup trước; nếu lỗi định dạng thì checkout đúng `v2.81.0` rồi làm lại.
- **Máy yếu:** giới hạn Docker Desktop khoảng 5 GB RAM, đóng ứng dụng thừa.
- **Lệch kích thước/hướng ở frame gối:** người 5 ghi vào `KIEM_HUONG.md`, chủ khúc sửa; nếu vẫn lệch, người 2 chốt theo `GUIDELINE.md` và ghi `QUYET_DINH.md`.
