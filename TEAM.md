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

- **Phần việc hoàn tất:** Khóa phạm vi ba workflow và đơn vị quan sát, tổng hợp Readiness Check, lập lộ trình 30–60–90 ngày và viết quy tắc Tiếp tục, Sửa, Dừng. Bản tổng hợp và memo được soạn với hỗ trợ của Codex.
- **Minh chứng:** Mục 1, phần Readiness Check, mục 5 và mục 7 của [dashboard v2](report/dashboard-v2.md) và [memo quyết định](report/decision-memo.md).
- **Bài học rút ra từ phần phụ trách:** Phép thử có lỗi cài sẵn giúp tìm chỗ cần sửa trong luồng duyệt. Muốn quyết định thử với dữ liệu thật, cần kiểm riêng quyền dùng nguồn, hiệu quả của lần duyệt và thời gian chuyển sang bảng tay.

### NguyenVanBa-2A202603489

- **Công việc đã làm:** Thiết kế luồng AS-IS và TO-BE cho 3 workflow (`W1`–`W3`) của Mimir Meeting Notes (Option C) trên cùng đơn vị quan sát; áp dụng khung phân vai Người–AI của Mollick (`Just Me` cho chọn nguồn, xác nhận mục có cờ xung đột, chốt bảng và tạm dừng; `Delegated` cho AI trích xuất nháp có trích dẫn; không dùng `Automated` cho bước chốt hạn); thiết kế cơ chế kiểm soát tin cậy ở 3 thời điểm (Trước/Khi có đầu ra/Sau khi dùng), tuyến bàn giao có SLA và đường lui cập nhật tay trong ≤ 15 phút; định nghĩa phần can thiệp ở Khối A và 2 chỉ số cấp sản phẩm (`M1`, `M2`) trong Khối B.
- **Minh chứng:** Mục 3 (phần can thiệp Khối A), Mục 4 (AS-IS/TO-BE, sơ đồ luồng TO-BE, kiểm soát 3 thời điểm và tuyến bàn giao) và dòng `M1`, `M2` tại Mục 6 (Khối B) trong [dashboard-v2.md](report/dashboard-v2.md).
- **Điều đã học:** Không thể giao mặc định bước chốt hạn cho AI hay kỳ vọng người dùng tự phát hiện lỗi nghe hợp lý khi thiếu trích dẫn tại chỗ. Tách rạch ròi tạo nháp (`Delegated`) với phê duyệt (`Just Me`), đồng thời thiết kế sẵn đường lui thủ công và công tắc tạm dừng có thời hạn rõ ràng là điều kiện bắt buộc trước khi thử trên dữ liệu thật.

### DoThiThanhBinh-2A202603709

- **Công việc đã làm:** Hoàn thiện bảng quét 5 vùng, triệu chứng, bằng chứng và nguyên nhân gốc `A1`, `A2`, và 4 chỉ số cấp workflow `M3`–`M6`. Có dùng Claude để đọc bài Day 17, 19, 25 và soạn nháp.
- **Minh chứng:** Mục 2, cột triệu chứng và bằng chứng ở Mục 3, dòng `M3`–`M6` ở Mục 6 trong [dashboard-v2.md](report/dashboard-v2.md).
<<<<<<< HEAD
- **Điều đã học:** Ba lượt thử với lỗi cài sẵn giúp xác định chỗ cần kiểm tra kỹ hơn ở bước chốt hạn, còn tần suất lỗi trong công việc thật cần được đo riêng. Khi so sánh luồng làm tay với luồng có AI, cần đo cả thời gian chốt và tỷ lệ bảng phải đính chính để biết việc chốt nhanh hơn có làm tăng công sửa sau đó hay không.
=======
- **Điều đã học:** Tester chọn bản C vì tiện chưa có nghĩa là họ kiểm tra đúng: cả 3 phiếu đều không ghi nhận ai bắt được hạn Slide sai. Tôi rút ra cần đo xem họ có mở nguồn và sửa hạn trước khi chốt không, thay vì chỉ hỏi thích bản nào; khi điều phối cũng không nên giải thích cơ chế trước lúc tester tự thử.
>>>>>>> b0c6a45 (docs(day26): add Binh learning note)
