
# TEAM · Track 5 · Day 08

- **Tên nhóm**: ZEPHYRUS
- **Lớp**: E305
- **Nhóm đọc chéo ma trận nghĩa vụ của chúng tôi**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 8 và capstone vào cột Phân công.

| STT | Tên GitHub           | Họ và tên           | MSSV        | Phân công |
| --: | -------------------- | ------------------- | ----------- | --------- |
|   1 | aialphaproduct       | Lưu Thanh Mỹ        | 2A202603532 | Chu trình 1 (`bac-eu.csv`); Lab 8 Bước 1–2 (`vai_caseco`, `bac_eu`, `can_cu_eu`); Capstone: mục Ngày 8 của Charter (#2) |
|   2 | thanhnt-da           | Nguyễn Trường Thành | 2A202603512 | Chu trình 2 (`so-sanh.csv`); Lab 8 Bước 3 (`muc_vn`, `can_cu_vn`), Bước 6 (`lab-8.md`, `labkit`, nộp bài) (#3) |
|   3 | dungtran16042003-afk | Nguyễn Tấn Dũng     | 2A202603734 | Chu trình 3 (`nist.csv`); Lab 8 Bước 4 (nghĩa vụ, `quyet_dinh`, `dieu_kien`); mở rộng `su-co.csv` (tùy chọn) (#4) |
|   4 | hann1holic           | Lê Huy Anh          | 2A202603786 | Lab 8 Bước 5 (`tranh-luan.md`); Capstone: `xep-loai-rui-ro.csv` (#5) |

## Vai trong ba chu trình và Lab 8

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to thẻ tình huống, đối chiếu tóm tắt luật, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-08/lab-8.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · EU AI Act | @aialphaproduct | @thanhnt-da | @dungtran16042003-afk |
| Chu trình 2 · Luật AI Việt Nam | @thanhnt-da | @dungtran16042003-afk | @hann1holic |
| Chu trình 3 · NIST AI RMF | @dungtran16042003-afk | @hann1holic | @aialphaproduct |
| Lab 8 | @hann1holic | @aialphaproduct | @thanhnt-da |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @aialphaproduct

- Việc đã làm: Điền `bac-eu.csv` (E1–E6, 2 CAM + 2 CAO + 1 MINH_BACH + 1 TOI_THIEU, có căn cứ Điều 5/Phụ lục III/Điều 50); điền `ma-tran.csv` cột `vai_caseco` và `bac_eu`/`can_cu_eu` cho cả 10 hệ thống U01–U10; `kiem_bac_eu.py` và `kiem_ma_tran.py` đều pass không còn ✗ hay !.
- Điều học được: EU AI Act phân biệt rõ nhà cung cấp và bên triển khai — CaseCo có thể vừa là `CA_HAI` cùng lúc (DriverFast: vừa xây vừa dùng); hệ thống chỉ hoạt động ở VN thì xếp `NGOAI_PHAM_VI` dù CaseCo đặt ở VN; suy luận cảm xúc (MoodCam) bị CẤM theo Điều 5(1)(f) dù chỉ thí điểm — không có ngoại lệ nào cho trường hợp này.

### @thanhnt-da

- Việc đã làm: Lập kế hoạch và phân công Lab 8 qua issue #1–#5; làm Chu trình 2 (`ngay-08/so-sanh.csv`, S1–S3 theo hai luật kèm mã nghĩa vụ, `kiem_so_sanh.py` sạch), Lab 8 Bước 3 (`muc_vn`, `can_cu_vn` cho U01–U10), viết cả ba câu và câu hỏi mang sang Ngày 9 trong `ngay-08/lab-8.md`; rà ma trận (sửa `vai_caseco` của U02, U05, U06, U07 thành `CA_HAI`, hạ U04 FaceCheck xuống `TOI_THIEU` vì xác minh 1:1); điền mục "Tuân thủ pháp luật về AI" của Charter; chạy `labkit` và `labkit --capstone` tới Sẵn sàng nộp.
- Điều học được: Hai luật xếp rủi ro cao theo hai cách khác nhau: EU xếp theo mục đích sử dụng (Phụ lục III), còn Việt Nam chỉ xếp cao khi hệ thống có tên trong danh mục QĐ 33/2026. Vì vậy cùng một DriverFast là rủi ro cao ở EU (Phụ lục III điểm 4(a)) nhưng chỉ rủi ro thấp ở Việt Nam, và ở Việt Nam ứng viên được bảo vệ chủ yếu bằng Luật 91/2025 và Bộ luật Lao động.

### @dungtran16042003-afk

- Việc đã làm: Điền `nist.csv` (N1–N8: 2 GOVERN, 2 MAP, 2 MEASURE, 2 MANAGE, mỗi dòng một câu lý do); rà cột Bước 4 của `ma-tran.csv` theo vai (bỏ `VN-PL` của nhà cung cấp khỏi các thẻ bên triển khai U04, U09, U10; thêm nghĩa vụ bên triển khai cho U02, U06; viết lại điều kiện U04, U05, U06, U10); đề xuất đổi vai U02, U05, U06, U07 sang `CA_HAI`; điền mở rộng `su-co.csv` K1–K4 theo Điều 73 EU AI Act và Điều 19 NĐ 142/2026. `kiem_nist.py`, `kiem_ma_tran.py`, `kiem_su_co.py` không còn ✗.
- Điều học được: Nghĩa vụ phải khớp với vai chứ không chỉ khớp bậc: `VN-PL` là việc của nhà cung cấp nên không gán cho bên triển khai, và một hệ thống CaseCo vừa xây vừa dùng là `CA_HAI`. Xếp NIST phải chọn trọng tâm của hoạt động (lập danh mục vừa hỗ trợ GOVERN vừa là bước MAP). Báo sự cố ở EU có ba hạn khác nhau (15, 10, 2 ngày) tùy loại sự cố, còn sự cố chỉ ở Việt Nam theo hạn riêng (72 giờ hoặc 05 ngày làm việc), và số liệu pháp luật phải kiểm lại với văn bản gốc.

### @hann1holic

- Việc đã làm: Đối chiếu U02 và U06 với Điều 6 và Phụ lục III, viết lập luận hai phía và câu hỏi cho Pháp chế. Dùng danh mục Ngày 7 để xếp loại đủ 11 hệ thống AI và tính số hệ thống rủi ro cao theo từng luật.
- Điều học được: Cần kiểm tra mục đích sử dụng và tác động lên quyết định trước khi xét ngoại lệ. Với hệ thống thuộc Phụ lục III, việc lập hồ sơ cá nhân loại trừ ngoại lệ Điều 6(3).

