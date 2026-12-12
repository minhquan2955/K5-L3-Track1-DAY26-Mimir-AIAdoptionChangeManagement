# TEAM — Danh sách thành viên nhóm

- **Tên nhóm:** Mimir
- **Nhóm trưởng:** Nguyễn Minh Quân ([minhquan2955](https://github.com/minhquan2955))
- **Repo nộp bài:** `K5-L3-Track1-DAY26-Mimir-AIAdoptionChangeManagement`

## Thành viên

| STT | Họ và tên | MSSV | Vai trò Day 26 | Phân công |
|---:|---|---|---|---|
| 1 | Nguyễn Minh Quân | 2A202603510 | Nhóm trưởng · Điều phối & Quyết định | Khóa phạm vi (`W1`–`W3`), Readiness Check, lộ trình 30–60–90 ngày, luật quyết định và tổng hợp `report/decision-memo.md` |
| 2 | Nguyễn Văn Ba | 2A202603489 | Workflow & Kiểm soát kỹ thuật | Thiết kế AS-IS/TO-BE (`W1`–`W3`), phân vai Người–AI theo Mollick, kiểm soát tin cậy 3 thời điểm, tuyến bàn giao/đường lui và chỉ số cấp sản phẩm (`M1`, `M2`) |
| 3 | Đỗ Thị Thanh Bình | 2A202603709 | Bằng chứng, QA & Đo lường workflow | Quét 5 vùng, tổng hợp bằng chứng Day 19/Day 25 cho nguyên nhân gốc (`A1`, `A2`), chỉ số cấp workflow (`M3`–`M6`) và phản biện chéo theo Rubric |

## INDIVIDUAL — Đóng góp của từng thành viên

### NguyenMinhQuan-2A202603510

- **Công việc đã làm:** *(Quân cập nhật sau khi hoàn thành phần việc)*
- **Minh chứng:** …
- **Điều đã học:** …

### NguyenVanBa-2A202603489

- **Công việc đã làm:** Thiết kế luồng AS-IS và TO-BE cho 3 workflow (`W1`–`W3`) của Mimir Meeting Notes (Option C) trên cùng đơn vị quan sát; áp dụng khung phân vai Người–AI của Mollick (`Just Me` cho chọn nguồn, xác nhận mục có cờ xung đột, chốt bảng và tạm dừng; `Delegated` cho AI trích xuất nháp có trích dẫn; không dùng `Automated` cho bước chốt hạn); thiết kế cơ chế kiểm soát tin cậy ở 3 thời điểm (Trước/Khi có đầu ra/Sau khi dùng), tuyến bàn giao có SLA và đường lui cập nhật tay trong ≤ 15 phút; định nghĩa phần can thiệp ở Khối A và 2 chỉ số cấp sản phẩm (`M1`, `M2`) trong Khối B.
- **Minh chứng:** Mục 3 (phần can thiệp Khối A), Mục 4 (AS-IS/TO-BE, sơ đồ luồng TO-BE, kiểm soát 3 thời điểm và tuyến bàn giao) và dòng `M1`, `M2` tại Mục 6 (Khối B) trong [dashboard-v2.md](report/dashboard-v2.md).
- **Điều đã học:** Không thể giao mặc định bước chốt hạn cho AI hay kỳ vọng người dùng tự phát hiện lỗi nghe hợp lý khi thiếu trích dẫn tại chỗ. Tách rạch ròi tạo nháp (`Delegated`) với phê duyệt (`Just Me`), đồng thời thiết kế sẵn đường lui thủ công và công tắc tạm dừng có thời hạn rõ ràng là điều kiện bắt buộc trước khi thử trên dữ liệu thật.

### DoThiThanhBinh-2A202603709

- **Công việc đã làm:** Hoàn thiện bảng quét 5 vùng, triệu chứng, bằng chứng và nguyên nhân gốc `A1`, `A2`, và 4 chỉ số cấp workflow `M3`–`M6`. Có dùng Claude để đọc bài Day 17, 19, 25 và soạn nháp.
- **Minh chứng:** Mục 2, cột triệu chứng và bằng chứng ở Mục 3, dòng `M3`–`M6` ở Mục 6 trong [dashboard-v2.md](report/dashboard-v2.md).
- **Điều đã học:** (bạn tự viết 1–2 câu)