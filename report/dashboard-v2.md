# Dashboard Hành Động v2 · Mimir Meeting Notes (Option C)

> **Ghi chú phân công:** Bản nháp này đã hoàn thiện **phần Workflow, Kiểm soát kỹ thuật, Tuyến bàn giao và Chỉ số cấp sản phẩm (`M1`, `M2`) của Nguyễn Văn Ba**. Các mục còn lại để trống có cấu trúc sẵn để **Nguyễn Minh Quân** và **Đỗ Thị Thanh Bình** điền và khớp nối khi ghép bài.

---

## 1. Khóa phạm vi và triệu chứng quan sát được (P1, P2) — *(Phần của Quân)*

*(Quân hoàn thiện chi tiết công cụ, nhóm người dùng chính, bảng 3 workflow `W1`–`W3`, triệu chứng quan sát được và quy tắc đơn vị quan sát. Các mã workflow đang thống nhất để khớp với Mục 4 bên dưới:)*
- **`W1`:** Chọn nguồn đầu vào và trích xuất bảng việc nháp.
- **`W2`:** Đối chiếu nguồn, xử lý xung đột hạn và chốt bảng việc.
- **`W3`:** Tiếp nhận báo lỗi sau chốt, đính chính và tạm dừng AI.

---

## 2. Chẩn đoán: Quét năm vùng, Nguyên nhân gốc và Chọn Framework (C1, C2, C3) — *(Phần của Bình & Quân)*

*(Bình hoàn thiện bảng quét 5 vùng và bằng chứng từ Day 19/Day 25 cho 2 nguyên nhân gốc `A1` — thiếu đối chiếu tại chỗ & cờ xung đột ở `W2`, và `A2` — thiếu khóa phạm vi nguồn ở `W1` & đường lui tạm dừng ở `W3`. Quân bổ sung Readiness Check).*

### Phân vai Người–AI theo Mollick *(Phần của Ba — cơ sở cho thiết kế ở Mục 4)*

- **Lý do chọn khung Mollick:** Ở Option C (Day 19), ranh giới giữa việc AI tự điền nháp và việc người dùng phải kiểm chứng/chốt bảng bị mờ, khiến người dùng dễ bấm chốt mà không rà lại ô hạn bị sai.
- **Tác động tới thiết kế:** **Không dùng mức `Automated`** cho bước chốt hạn hoặc gửi bảng trong giai đoạn pilot.
  - **`Just Me` (Người làm & chịu trách nhiệm):** Chọn/dán đoạn nguồn được phép đọc (`W1`), quyết định hạn cuối cùng cho dòng có cờ xung đột hoặc `"Hạn chưa rõ"` và bấm chốt gửi bảng (`W2`), kích hoạt tạm dừng & chuyển cập nhật tay (`W3`).
  - **`Delegated` (AI làm nháp, người kiểm theo tiêu chí):** Trích xuất đầu việc, người nhận, hạn nháp kèm **trích dẫn nguyên văn nguồn gốc** và tự động gắn cờ đỏ `"Xung đột nguồn"` / cờ vàng `"Hạn chưa rõ"` (`W1` → `W2`).

---

## 3. Khối A · Bảng Chẩn đoán và Can thiệp (T1, D1)

*(Bình điền cột Triệu chứng/Bằng chứng/Nguyên nhân; Ba đã hoàn thiện cột Framework, Can thiệp chính và Owner kỹ thuật).*

| Mã | Triệu chứng · Vùng · Workflow *(Bình)* | Bằng chứng & Nguyên nhân gốc *(Bình)* | Framework & Can thiệp chính *(Ba)* | Owner · Điều kiện hoàn thành *(Ba & Quân)* | Chỉ số liên kết (Khối B) |
|---|---|---|---|---|---|
| **`A1`** | *(Bình điền · `W2`)* | *(Bình điền: thiếu đối chiếu tại chỗ & cờ xung đột ở `W2`)* | **Framework:** Chuỗi kiểm soát tin cậy (Khi có đầu ra) + Mollick (`Delegated` nháp có nguồn / `Just Me` chốt mục có cờ).<br>**Can thiệp:** (1) Hiển thị trích dẫn biên bản & tin nhắn Zalo ngay cạnh mỗi ô hạn ở `W2`; (2) Tự động gắn cờ đỏ `"Xung đột nguồn"` (ca Slide) hoặc cờ vàng `"Hạn chưa rõ"` (ca Use Case); (3) Khóa nút *"Chốt & chia sẻ bảng"* cho tới khi nhóm phó mở xem nguồn và bấm xác nhận từng dòng có cờ. | **Ba** dựng Option C v2 (Ngày 1–7); **Bình** chạy test mù (Ngày 8–20).<br>**Hoàn thành khi:** Bản demo có đủ 2 ca chuẩn (Slide xung đột, Use Case thiếu hạn), khóa được nút chốt khi chưa duyệt cờ và đạt `M1 ≥ 85%`. | `M1` *(Ba)*, `M3`–`M5` *(Bình)* |
| **`A2`** | *(Bình điền · `W1`, `W3`)* | *(Bình điền: thiếu khóa phạm vi nguồn ở `W1` & quy trình tạm dừng ở `W3`)* | **Framework:** Chuỗi kiểm soát tin cậy (Trước & Sau đầu ra) + Mollick (`Just Me` cho chọn nguồn & tạm dừng).<br>**Can thiệp:** (1) Thêm màn hình bắt buộc ở `W1`: nhóm phó tự dán/tải riêng đoạn biên bản và đoạn chat đã được đồng ý (không cấp quyền đọc toàn bộ nhóm chat), kèm hộp tích xác nhận đồng ý nguồn; (2) Thiết lập công tắc tạm dừng AI ở `W3` chuyển sang mẫu bảng thủ công trong ≤ 15 phút và diễn tập trên dữ liệu giả. | **Ba** (R: dựng màn hình khóa nguồn & công tắc tạm dừng); **Quân** (A: duyệt checklist đồng ý & biên bản diễn tập Ngày 21–30).<br>**Hoàn thành khi:** Diễn tập ngắt AI chuyển cập nhật tay đạt ≤ 15 phút, `M2 = 0`. | `M2` *(Ba)*, `M4`, `M6` *(Bình)* |

---

## 4. Thiết kế Workflow (AS-IS vs. TO-BE), Kiểm soát 3 thời điểm và Tuyến bàn giao (T1, T2) — *(Phần của Ba)*

### 4.1. Sơ đồ luồng TO-BE tổng thể (phân vai Mollick & chốt kiểm soát)

```mermaid
flowchart LR
    S["Kết thúc họp · có biên bản + đoạn chat"] --> W1["W1 · Just Me: Nhóm phó chọn đoạn nguồn đã đồng ý & tích xác nhận"]
    W1 --> AI["W1 · Delegated: AI trích xuất bảng nháp + gắn trích dẫn cạnh hạn + gắn cờ Xung đột / Hạn chưa rõ"]
    AI --> W2["W2 · Just Me: Nhóm phó kiểm từng dòng có cờ, chọn nguồn đúng hoặc giữ 'Hạn chưa rõ'"]
    W2 -->|Chưa duyệt hết cờ| BLOCK["Chặn nút Chốt bảng · yêu cầu xác minh"]
    BLOCK --> W2
    W2 -->|Đã xác nhận đủ| OUT["Chia sẻ bảng việc chốt cho cả nhóm"]
    OUT --> W3{"W3 · Có báo lỗi sau chốt hoặc đọc ngoài phạm vi?"}
    W3 -->|Không| DONE["Đóng ca · lưu số đo ẩn danh"]
    W3 -->|Sai hạn / người nhận| FIX["Nhóm phó đính chính trong 2 giờ · ghi phiếu lỗi cho Bình/Ba"]
    W3 -->|Đọc ngoài phạm vi / lỗi lặp| STOP["Just Me: Ba R / Quân A ngắt AI trong 15 phút → Đường lui cập nhật tay"]
```

### 4.2. So sánh AS-IS và TO-BE theo cùng đơn vị công việc (1 phiên chốt bảng sau họp)

| Mục so sánh | AS-IS (Option C tại Day 19) | TO-BE (Option C v2 sau can thiệp `A1`, `A2`) |
|---|---|---|
| **Bắt đầu & Kết thúc** | Bắt đầu: kết thúc họp, có biên bản & chat.<br>Kết thúc: nhóm phó bấm chốt và gửi bảng. | **Giữ nguyên điểm bắt đầu và điểm kết thúc** để so sánh trước–sau công bằng trên cùng đơn vị quan sát (1 phiên chốt bảng). |
| **Từng bước & Phân vai Người–AI** | • `W1`: AI nhận biên bản & nguồn chat nhưng chưa có màn hình chọn lọc đoạn được phép.<br>• `W2`: AI điền sẵn toàn bộ bảng (mờ ranh giới duyệt); không có trích dẫn cạnh hạn; nhóm phó dễ bấm chốt ngay dù hạn Slide sai.<br>• `W3`: Chưa có quy trình ghi lỗi hay tạm dừng. | • `W1`: **Just Me** (Nhóm phó tự dán/tải riêng đoạn nguồn đã được đồng ý + tích xác nhận) → **Delegated** (AI trích xuất nháp kèm trích dẫn nguyên văn và tự gắn cờ đỏ `"Xung đột nguồn"` / cờ vàng `"Hạn chưa rõ"`).<br>• `W2`: **Just Me** (Nhóm phó đối chiếu ngay trích dẫn song song tại ô hạn; hệ thống khóa nút Chốt cho tới khi duyệt hết dòng có cờ; mục chưa rõ giữ nguyên nhãn `"Hạn chưa rõ"` và gắn thẻ hỏi lại).<br>• `W3`: **Just Me** (Nhóm phó tiếp nhận báo lỗi đính chính; Ba = R, Quân = A kích hoạt ngắt AI nếu lỗi phạm vi hoặc lỗi lặp). |
| **Bàn giao** | Không có quy chuẩn thông tin tối thiểu hay thời hạn phản hồi khi phát hiện sai lệch hoặc thiếu hạn. | • **Bàn giao mục `"Hạn chưa rõ"` (`W2` → Thành viên liên quan):** Nhóm phó gắn tên người phụ trách trong kênh nhóm kèm câu hỏi chốt hạn; hạn phản hồi **24 giờ**; quá hạn → chuyển Trưởng nhóm pilot chốt hạn tạm.<br>• **Bàn giao báo lỗi chất lượng (`W3` → Nhóm phó & Bình/Ba):** Thành viên gửi mã dòng + đoạn trích nguồn đúng; Nhóm phó đính chính bảng trong **2 giờ**; Ba/Bình ghi nhận lỗi phân tích trong **24 giờ**.<br>• **Bàn giao sự cố phạm vi dữ liệu (`W3` → Ba & Quân):** Bất kỳ thành viên nào báo nghi ngờ đọc ngoài đoạn đồng ý → Ba (R) ngắt xử lý AI và Quân (A) thông báo nhóm pilot trong **≤ 15 phút**; quá hạn 15 phút nếu Ba không phản hồi → Quân trực tiếp thông báo ngừng nhập liệu vào công cụ và chuyển ngay sang bảng thủ công. |
| **Đường lui (Fallback)** | Không có đường lui chuẩn; thành viên tự sửa rời rạc trong chat dễ bỏ sót người làm phần phụ thuộc. | • **AI thiếu căn cứ / mâu thuẫn không tự giải được:** Giữ trạng thái `"Hạn chưa rõ"`, tuyệt đối không tự đoán ngày.<br>• **AI không truy cập được / bị tắt tạm dừng / trả sai lặp lại:** Chuyển ngay sang **Mẫu bảng phân công thủ công (Google Sheet/Markdown chuẩn)** do Nhóm phó tự điền từ biên bản họp trong vòng 15 phút và ghim trên kênh nhóm, giữ nguyên quy ước báo cáo tiến độ để công việc nhóm không bị tắc. |

### 4.3. Kiểm soát tin cậy ở ba thời điểm (T2)

| Thời điểm | Cơ chế kiểm soát cụ thể | Người chịu trách nhiệm (Owner) | Dấu hiệu theo dõi |
|---|---|---|---|
| **Trước khi AI xử lý (`W1`)** | Chỉ cho phép nhập thủ công (dán/tải) đoạn biên bản và đoạn chat đã được thành viên đồng ý theo Checklist đồng ý nguồn; **cấm kết nối đọc toàn bộ nhóm chat**; hiển thị cảnh báo ẩn danh/xóa dữ liệu sau phiên thử. | **Nhóm phó** (kiểm đầu vào từng phiên); **Quân** (duyệt Checklist & rà cố vấn bảo mật). | Tỷ lệ phiên có tích xác nhận phạm vi nguồn (= 100%); số ca đọc/nhập ngoài phạm vi (`M2` = 0). |
| **Khi có đầu ra AI (`W2`)** | Mọi ô hạn do AI điền bắt buộc kèm trích dẫn ngắn nguyên văn nguồn gốc; khi biên bản và chat khác nhau hoặc thiếu ngày, tự động gắn cờ nổi bật và **chặn nút "Chốt bảng"** cho tới khi nhóm phó bấm xác nhận từng dòng có cờ (chọn nguồn đúng hoặc giữ `"Hạn chưa rõ"`). | **Ba** (duy trì logic gắn trích dẫn/cờ & khóa nút chốt); **Nhóm phó** (người duyệt cuối từng dòng). | Tỷ lệ đầu ra AI thô trích đúng hạn & gắn cờ đúng (`M1`); tỷ lệ người dùng tự phát hiện và sửa đúng lỗi hạn sai (`M3`). |
| **Sau khi dùng đầu ra (`W3`)** | QA mẫu 100% bảng chốt trong giai đoạn pilot hẹp (đối chiếu với biên bản gốc); mở kênh báo lỗi 1 dòng cố định trên kênh nhóm; áp dụng **công tắc tạm dừng**: nếu xảy ra ≥ 1 sự cố đọc ngoài phạm vi HOẶC ≥ 2 bảng liên tiếp sai hạn nghiêm trọng, tắt ngay bước AI trích xuất (`W1`) và chuyển sang bảng thủ công. | **Bình** (QA mẫu & tổng hợp phiếu lỗi); **Ba** (R — ngắt hệ thống & sửa lỗi); **Quân** (A — quyết định tạm dừng/mở lại). | Tỷ lệ bảng phải đính chính sau chốt (`M4`); thời gian hoàn tất tạm dừng & chuyển cập nhật tay (`M6`). |

---

## 5. Lộ trình 30–60–90 ngày (T3) — *(Phần của Quân)*

*(Quân hoàn thiện bảng lộ trình 0–30, 31–60, 61–90 ngày gồm việc phải xong, phụ trách, dữ liệu cần xem, điều kiện qua mốc và việc làm nếu không qua).*

---

## 6. Khối B · Chỉ số đo lường và hành động (D1, D2)

*(Ba đã hoàn thiện 2 chỉ số cấp sản phẩm `M1`, `M2`; Bình bổ sung các chỉ số cấp workflow `M3`–`M6` bên dưới. Quy ước chung: mẫu số = 0 ghi `N/A`, không quy về `0%`; tách bạch đầu ra AI thô `M1` với đầu ra sau người duyệt).*

| Mã | Tên chỉ số · Cấp · Tầng | Liên kết Khối A | Công thức & Đơn vị | Baseline (hiện tại) | Target & Ngưỡng hành động | Dữ liệu đo (nguồn tái kiểm) | Owner & Hành động ngay khi xấu |
|---|---|---|---|---|---|---|---|
| **`M1`** *(Ba)* | **Tỷ lệ đầu ra AI thô đúng hạn & gắn cờ đúng**<br>• *Cấp:* Sản phẩm<br>• *Tầng:* Chất lượng/Tin cậy | `A1` | `(Số đầu việc AI thô điền đúng hạn HOẶC gắn đúng cờ Xung đột/Hạn chưa rõ) / (Tổng số đầu việc kiểm thử) × 100%`<br>• *Đơn vị:* `%` (đo trên đầu ra AI **trước khi** người sửa). | **Chưa đo** *(Day 19 phản hồi AI là kịch bản dựng sẵn, cố tình cài 1 lỗi hạn Slide chưa có cờ).*<br>**Kế hoạch đo:** Ba chấm trên bộ 15 đầu việc chuẩn (5 ca xung đột, 5 ca thiếu hạn, 5 ca rõ) vào Ngày 7. | • **Target:** `≥ 85%` (vòng giả Ngày 30) và `≥ 90%` (pilot thật Ngày 60).<br>• **Chiều tốt:** Cao hơn.<br>• **Ngưỡng xấu:** `< 85%` ở Ngày 30 hoặc `< 80%` ở pilot thật. | Bảng chấm bộ ca chuẩn ẩn danh (`eval-set-log`), trường: `ma_ca`, `loai_ca`, `han_AI`, `co_AI`, `dap_an_chuan`, `dat_khong`. Tần suất: mỗi lần cập nhật logic và hằng tuần khi pilot. | **Ba:** Nếu `< 85%`, chặn không đưa lên pilot thật; phân loại lỗi theo nhóm (xung đột vs. thiếu hạn), sửa quy tắc trích dẫn/cờ và chạy lại toàn bộ bộ ca chuẩn. Nếu trong pilot thật `< 80%`, tắt tự điền ô hạn (chỉ hiển thị trích dẫn). |
| **`M2`** *(Ba)* | **Số sự cố đọc/nhập dữ liệu ngoài phạm vi nguồn đã đồng ý**<br>• *Cấp:* Sản phẩm<br>• *Tầng:* Chất lượng/Tin cậy (An toàn) | `A2` | `Tổng số phiên có dữ liệu đầu vào hoặc trích dẫn xuất ra nằm ngoài đoạn biên bản/chat đã được xác nhận đồng ý`<br>• *Đơn vị:* `Số ca sự cố` (đếm tuyệt đối, không chia trung bình). | **Chưa đo** trên dữ liệu thật *(Day 19 dùng dữ liệu giả; chưa có cơ chế khóa nguồn nên T3 lo ngại).*<br>**Kế hoạch đo:** Quân kiểm tra 100% nhật ký nguồn ở buổi diễn tập Ngày 21–30 và sau mỗi phiên pilot thật. | • **Target:** `0 sự cố`.<br>• **Chiều tốt:** Bằng 0.<br>• **Ngưỡng xấu (Dừng ngay):** `≥ 1 sự cố`. | Nhật ký xác nhận phạm vi nguồn ẩn danh (`scope-consent-log`) + báo cáo sự cố `W3`, trường: `ma_phien`, `da_tich_dong_y`, `ngoai_pham_vi_khong`. Tần suất: 100% phiên. | **Ba (R) & Quân (A):** Nếu `≥ 1 sự cố`, **Dừng ngay lập tức** xử lý AI trong ≤ 15 phút, xóa bản nháp/log chứa đoạn ngoài phạm vi, thông báo nhóm pilot chuyển sang mẫu bảng thủ công và rà lại cơ chế khóa nguồn với cố vấn bảo mật. |
| **`M3`–`M6`** *(Bình)* | *(Bình bổ sung các chỉ số cấp workflow: tỷ lệ tự phát hiện lỗi hạn sai `M3`, tỷ lệ đính chính sau chốt `M4`, thời gian trung vị chốt bảng `M5`, thời gian tạm dừng `M6`)* | `A1`, `A2` | *(Bình điền)* | *(Bình điền)* | *(Bình điền)* | *(Bình điền)* | *(Bình điền)* |

---

## 7. Luật quyết định: Tiếp tục · Sửa · Dừng (D3) — *(Phần của Quân)*

*(Quân hoàn thiện thứ tự ưu tiên khi chỉ số trái chiều và bảng quy tắc cho 3 nhánh Dừng / Sửa / Tiếp tục khớp với `M1`–`M6` và `report/decision-memo.md`).*
