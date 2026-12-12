# Dashboard Hành Động v2 · Mimir Meeting Notes (Option C)

**Quyết định hiện tại: Sửa.** Hoàn thiện và kiểm thử Option C trên dữ liệu giả trước khi đề nghị dùng dữ liệu thật. Day 19 cung cấp quan sát từ nguyên mẫu dùng câu trả lời dựng sẵn. Các phép đo trong lộ trình là kế hoạch.

---

## 1. Khóa phạm vi và triệu chứng quan sát được (P1, P2)

**Công cụ và người dùng chính.** Mimir Meeting Notes (Option C) hỗ trợ nhóm phó phụ trách tổng hợp đầu việc sau họp của nhóm Mimir. Nhóm phó chịu trách nhiệm chốt bảng việc để các thành viên biết việc, người nhận và hạn. Trưởng nhóm pilot xử lý hạn quá hạn phản hồi. Quân phụ trách quyết định chạy, dừng và mở lại pilot.

| Workflow | Điểm bắt đầu và đầu vào | Đầu ra và điểm kết thúc | Ngoài phạm vi hoặc chuyển cấp |
|---|---|---|---|
| `W1` · Chọn nguồn và tạo bảng nháp | Nhóm phó bắt đầu tổng hợp sau họp, dùng phần biên bản và tin nhắn về đầu việc đã được đồng ý cho phép sử dụng. Khi làm tay, nhóm phó đọc nguồn và ghi nháp. | Nhóm phó nhận bảng nháp gồm đầu việc, người nhận và hạn. Với Option C v2, nháp kèm trích dẫn và cờ để vào `W2`. | Thiếu quyền hoặc thiếu nguồn tối thiểu thì dùng bảng tay với nguồn được phép. |
| `W2` · Đối chiếu và chốt bảng | Nhóm phó nhận bảng nháp, đối chiếu với biên bản và tin nhắn đã chọn, xử lý các hạn mâu thuẫn hoặc chưa rõ. | Bảng do nhóm phó duyệt được chia sẻ vào kênh nhóm. Hạn chưa xác minh được vẫn mang nhãn “Hạn chưa rõ” và có người nhận câu hỏi. | Hạn chưa rõ quá 24 giờ chuyển trưởng nhóm pilot. |
| `W3` · Đính chính và xử lý sự cố | Thành viên báo sai hạn, sai người nhận hoặc nghi ngờ đọc ngoài phạm vi. Nhóm phó nhận mã dòng và nguồn để kiểm tra. | Nhóm nhận bảng đính chính hoặc bảng tay nếu phải ngắt AI. Bình ghi kết quả và trạng thái sự cố. | Nghi ngờ đọc ngoài phạm vi chuyển ngay Ba và Quân. Theo dõi thời gian chuyển bảng tay riêng qua `M6`. |

**Triệu chứng.** Ở bước duyệt bảng `W2` trong thử nghiệm Option C Day 19, hạn Slide hiển thị Chủ nhật trong khi tin nhắn nêu thứ Bảy. Không phiếu nào trong 3 lượt thử ghi nhận người thử phát hiện hoặc sửa lỗi trước khi chốt. Đây là tín hiệu quan sát từ lỗi được cài sẵn, với ba lượt thử cùng thứ tự A → B → C. Mức độ lặp lại trong công việc thật còn chưa rõ.

**Đơn vị quan sát.** Một ca là một phiên nhóm phó tổng hợp một bảng việc sau họp. Với `M4` và `M5`, chỉ tính các phiên đã chốt và chia sẻ, có cùng loại nguồn đã được phép dùng. Bản nháp lặp và bản đính chính mang cùng mã ca. Phiên chưa chốt hoặc chuyển bảng tay được ghi riêng cùng lý do. Lỗi nguồn vẫn được tính vào `M2` dù ca chưa chốt.

---

## 2. Chẩn đoán: Quét năm vùng, nguyên nhân gốc và chọn framework (C1, C2, C3)

| Vùng | Tín hiệu đã thấy (kèm nguồn) | Điều chưa biết | Đánh dấu |
|---|---|---|---|
| Sẵn sàng | Chỉ 1/3 lượt phỏng vấn kể được việc phải dò lại người nhận, nhóm kết luận "chưa đủ bằng chứng" (Day 17). Mimir mới chạy trên dữ liệu giả với câu trả lời viết sẵn, thiết kế cho đọc toàn bộ chat nhóm (Day 19). Chưa có người phụ trách bảo vệ dữ liệu (Day 25). | Thành viên có đồng ý cho AI đọc chat không; ai có quyền duyệt cho chạy thử; vấn đề có lặp lại ở nhóm khác không. | Có tín hiệu |
| Workflow | Trong ca được kể, công việc đi qua Google Meet, Google Doc và Zalo; ảnh sơ đồ gửi qua Zalo, nhóm phó tự tải rồi chèn vào Doc (Day 17, 1 ca). Mimir là trang thử riêng, chưa nối với các công cụ này (Day 19, Day 25). | Khi dùng thật, nhóm phó có phải dán lại biên bản và chat vào Mimir không, tốn bao lâu; bảng chốt xong có phải chép sang chỗ khác không. | Có tín hiệu |
| Con người | 2/3 tester chọn bản AI tự điền (C), 1/3 chọn bản hỏi trước (B). Tester T3 lúc đầu thấy B và C giống nhau và chưa hiểu bối cảnh ở màn hình đầu (Day 19). | Người dùng có dùng lại trong việc thật không; nếu không giải thích trước và đổi thứ tự thử thì họ chọn gì. Chưa chấm ADKAR. | Chưa đủ dữ liệu |
| Tin cậy | AI bị cài sẵn lỗi hạn Slide (ghi Chủ nhật, tin nhắn nói thứ 7); cả 3 phiếu đều không ghi nhận tester phát hiện. Nguồn của dòng này chỉ dẫn về biên bản, không dẫn tin Zalo mâu thuẫn. Chưa có nút tắt AI (Day 19). | Model thật sai bao nhiêu; tester thật sự không thấy lỗi hay do cách ghi chép không bắt được thao tác. | Có tín hiệu |
| Đo lường | Mới có 3 phiên thử định tính, đều theo thứ tự A → B → C và có thể bị lời giải thích của người điều phối ảnh hưởng (Day 19). Chưa có số đo trước và sau về thời gian chốt bảng hay số hạn sai (Day 25). | Hiện nay chốt một bảng mất bao lâu, sai bao nhiêu; ai ghi số và ghi ở đâu. | Có tín hiệu |

Nguồn: [Day 17](https://github.com/minhquan2955/K5-Track1-Day17-Mimir) · [Day 19](https://github.com/minhquan2955/K5-Track1-Day19-Mimir) · [Day 25](https://github.com/minhquan2955/K5-L3-Track1-DAY25-Mimir-Team-Stakeholder-Management)

### Readiness Check

| Điều kiện | Đánh giá hiện tại | Tác động đến quyết định |
|---|---|---|
| Mục tiêu | **Đạt để thiết kế thử.** Đầu ra là bảng việc do nhóm phó chốt. Day 17 có một ca phải dò lại người nhận và Day 19 ghi nhận tín hiệu lỗi hạn lọt qua bước duyệt. Tần suất ngoài buổi thử chưa rõ. | Giới hạn ở một nhóm và một loại bảng. Bình ghi baseline làm tay cho tỷ lệ đính chính và thời gian chốt. |
| Điều kiện nền | **Chưa đạt để dùng dữ liệu thật.** Day 19 dùng dữ liệu giả và thiết kế đọc toàn bộ chat. Việc đồng ý nguồn và người được giao phụ trách dữ liệu chưa được xác nhận. | Ba làm bước khóa nguồn ở `W1`. Quân xác nhận quyền dùng từng loại nguồn và người phụ trách dữ liệu trước khi cho phép pilot thật. |
| Khả năng duy trì | **Chưa đạt.** Tuyến bàn giao và công tắc tạm dừng mới ở mức thiết kế. Chưa có biên bản diễn tập hoặc số đo `M6`. | Ba và nhóm phó diễn tập ngắt AI và chuyển sang bảng tay. Bình ghi thời gian, Quân kiểm điều kiện qua mốc ngày 30. |

Readiness Check giúp đặt điều kiện bắt đầu pilot. Kết quả thử nghiệm Day 19 đủ để ưu tiên sửa cách hiện nguồn và cảnh báo, còn quyền dùng dữ liệu và khả năng chuyển sang bảng tay phải được kiểm riêng.

### Phân vai Người–AI theo Mollick *(Phần của Ba — cơ sở cho thiết kế ở Mục 4)*

- **Lý do chọn khung Mollick:** Ở Option C (Day 19), ranh giới giữa việc AI tự điền nháp và việc người dùng phải kiểm chứng/chốt bảng bị mờ, khiến người dùng dễ bấm chốt mà không rà lại ô hạn bị sai.
- **Tác động tới thiết kế:** **Không dùng mức `Automated`** cho bước chốt hạn hoặc gửi bảng trong giai đoạn pilot.
  - **`Just Me` (Người làm & chịu trách nhiệm):** Chọn/dán đoạn nguồn được phép đọc (`W1`), quyết định hạn cuối cùng cho dòng có cờ xung đột hoặc `"Hạn chưa rõ"` và bấm chốt gửi bảng (`W2`), kích hoạt tạm dừng & chuyển cập nhật tay (`W3`).
  - **`Delegated` (AI làm nháp, người kiểm theo tiêu chí):** Trích xuất đầu việc, người nhận, hạn nháp kèm **trích dẫn nguyên văn nguồn gốc** và tự động gắn cờ đỏ `"Xung đột nguồn"` / cờ vàng `"Hạn chưa rõ"` (`W1` → `W2`).

---

## 3. Khối A · Bảng Chẩn đoán và Can thiệp (T1, D1)

| Mã | Triệu chứng · Vùng · Workflow *(Bình)* | Bằng chứng & Nguyên nhân gốc *(Bình)* | Framework & Can thiệp chính *(Ba)* | Owner · Điều kiện hoàn thành *(Ba & Quân)* | Chỉ số liên kết (Khối B) |
|---|---|---|---|---|---|
| **`A1`** | Hạn AI điền sai có thể vào bảng mà người theo dõi không phát hiện (ca Slide: AI ghi Chủ nhật, tin nhắn nói thứ 7) · Tin cậy · `W2` | **Bằng chứng:** Day 19 (03/12/2026, dữ liệu giả, bản C): 0/3 phiếu ghi nhận tester phát hiện hoặc sửa hạn Slide sai. **Nguyên nhân gốc:** nguồn cạnh dòng Slide chỉ dẫn về biên bản, không hiện tin nhắn mâu thuẫn và không gắn cờ, nên mục AI đã ghi trông như đã chắc chắn. **Hạn chế:** chỉ 3 phiên, cùng thứ tự A → B → C, điều phối có giải thích trước; chưa đo trong ca làm việc thật. | **Framework:** Chuỗi kiểm soát tin cậy (Khi có đầu ra) + Mollick (`Delegated` nháp có nguồn / `Just Me` chốt mục có cờ).<br>**Can thiệp:** (1) Hiển thị trích dẫn biên bản & tin nhắn Zalo ngay cạnh mỗi ô hạn ở `W2`; (2) Tự động gắn cờ đỏ `"Xung đột nguồn"` (ca Slide) hoặc cờ vàng `"Hạn chưa rõ"` (ca Use Case); (3) Khóa nút *"Chốt & chia sẻ bảng"* cho tới khi nhóm phó mở xem nguồn và bấm xác nhận từng dòng có cờ. | **Ba** dựng Option C v2 (Ngày 1–7); **Bình** chạy test mù (Ngày 8–20).<br>**Hoàn thành khi:** Bản demo có đủ 2 ca chuẩn (Slide xung đột, Use Case thiếu hạn), khóa được nút chốt khi chưa duyệt cờ và đạt `M1 ≥ 85%`. | `M1` *(Ba)*, `M3`–`M5` *(Bình)* |
| **`A2`** | Người dùng không rõ AI được đọc gì, và chưa có cách tắt khi AI xử lý sai · Tin cậy, Sẵn sàng · `W1`, `W3` | **Bằng chứng:** Day 19: 1/3 tester (T3) hỏi phải tách rõ AI được đọc gì; bản B, C đọc toàn bộ chat, gồm cả tin không liên quan; bản C chưa có nút tắt AI. **Nguyên nhân gốc:** thiết kế chưa có bước chọn nguồn trước khi AI đọc và chưa có quy trình tạm dừng được diễn tập (Day 25 mới lên kế hoạch). **Hạn chế:** mối lo mới từ 1 tester; chưa xảy ra sự cố thật vì chỉ dùng dữ liệu giả. | **Framework:** Chuỗi kiểm soát tin cậy (Trước & Sau đầu ra) + Mollick (`Just Me` cho chọn nguồn & tạm dừng).<br>**Can thiệp:** (1) Thêm màn hình bắt buộc ở `W1`: nhóm phó tự dán/tải riêng đoạn biên bản và đoạn chat đã được đồng ý (không cấp quyền đọc toàn bộ nhóm chat), kèm hộp tích xác nhận đồng ý nguồn; (2) Thiết lập công tắc tạm dừng AI ở `W3` chuyển sang mẫu bảng thủ công trong ≤ 15 phút và diễn tập trên dữ liệu giả. | **Ba** (R: dựng màn hình khóa nguồn & công tắc tạm dừng); **Quân** (A: duyệt checklist đồng ý & biên bản diễn tập Ngày 21–30).<br>**Hoàn thành khi:** Diễn tập ngắt AI chuyển cập nhật tay đạt ≤ 15 phút, `M2 = 0`. | `M2` *(Ba)*, `M4`, `M6` *(Bình)* |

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

AS-IS dưới đây mô tả nguyên mẫu Option C tại Day 19 trên dữ liệu giả. Baseline nghiệp vụ cho `M4` và `M5` lấy từ các ca làm bảng tay có phạm vi tương đương.

| Mục so sánh | AS-IS (Option C tại Day 19) | TO-BE (Option C v2 sau can thiệp `A1`, `A2`) |
|---|---|---|
| **Bắt đầu & Kết thúc** | Bắt đầu: kết thúc họp, có biên bản & chat.<br>Kết thúc: nhóm phó bấm chốt và gửi bảng. | **Giữ nguyên điểm bắt đầu và điểm kết thúc** để so sánh trước–sau công bằng trên cùng đơn vị quan sát (1 phiên chốt bảng). |
| **Từng bước & Phân vai Người–AI** | • `W1`: AI nhận biên bản & nguồn chat nhưng chưa có màn hình chọn lọc đoạn được phép.<br>• `W2`: AI điền sẵn toàn bộ bảng (mờ ranh giới duyệt); mục Slide chỉ dẫn về biên bản và thiếu trích dẫn tin nhắn mâu thuẫn; phiếu thử không ghi nhận hạn sai được phát hiện.<br>• `W3`: Chưa có quy trình ghi lỗi hay tạm dừng. | • `W1`: **Just Me** (Nhóm phó tự dán/tải riêng đoạn nguồn đã được đồng ý + tích xác nhận) → **Delegated** (AI trích xuất nháp kèm trích dẫn nguyên văn và tự gắn cờ đỏ `"Xung đột nguồn"` / cờ vàng `"Hạn chưa rõ"`).<br>• `W2`: **Just Me** (Nhóm phó đối chiếu ngay trích dẫn song song tại ô hạn; hệ thống khóa nút Chốt cho tới khi duyệt hết dòng có cờ; mục chưa rõ giữ nguyên nhãn `"Hạn chưa rõ"` và gắn thẻ hỏi lại).<br>• `W3`: **Just Me** (Nhóm phó tiếp nhận báo lỗi đính chính; Ba = R, Quân = A kích hoạt ngắt AI nếu lỗi phạm vi hoặc lỗi lặp). |
| **Bàn giao** | Không có quy chuẩn thông tin tối thiểu hay thời hạn phản hồi khi phát hiện sai lệch hoặc thiếu hạn. | • **Bàn giao mục `"Hạn chưa rõ"` (`W2` → Thành viên liên quan):** Nhóm phó gắn tên người phụ trách trong kênh nhóm kèm câu hỏi chốt hạn; hạn phản hồi **24 giờ**; quá hạn → chuyển Trưởng nhóm pilot chốt hạn tạm.<br>• **Bàn giao báo lỗi chất lượng (`W3` → Nhóm phó & Bình/Ba):** Thành viên gửi mã dòng + đoạn trích nguồn đúng; Nhóm phó đính chính bảng trong **2 giờ**; Ba/Bình ghi nhận lỗi phân tích trong **24 giờ**.<br>• **Bàn giao sự cố phạm vi dữ liệu (`W3` → Ba & Quân):** Bất kỳ thành viên nào báo nghi ngờ đọc ngoài đoạn đồng ý → Ba (R) ngắt xử lý AI và Quân (A) thông báo nhóm pilot trong **≤ 15 phút**; quá hạn 15 phút nếu Ba không phản hồi → Quân trực tiếp thông báo ngừng nhập liệu vào công cụ và chuyển ngay sang bảng thủ công. |
| **Đường lui (Fallback)** | Không có đường lui chuẩn; thành viên tự sửa rời rạc trong chat dễ bỏ sót người làm phần phụ thuộc. | • **AI thiếu căn cứ / mâu thuẫn không tự giải được:** Giữ trạng thái `"Hạn chưa rõ"`, tuyệt đối không tự đoán ngày.<br>• **AI không truy cập được / bị tắt tạm dừng / trả sai lặp lại:** Chuyển ngay sang **Mẫu bảng phân công thủ công (Google Sheet/Markdown chuẩn)** do Nhóm phó tự điền từ biên bản họp trong vòng 15 phút và ghim trên kênh nhóm, giữ nguyên quy ước báo cáo tiến độ để công việc nhóm không bị tắc. |

### 4.3. Kiểm soát tin cậy ở ba thời điểm (T2)

| Thời điểm | Cơ chế kiểm soát cụ thể | Người chịu trách nhiệm (Owner) | Dấu hiệu theo dõi |
|---|---|---|---|
| **Trước khi AI xử lý (`W1`)** | Chỉ cho phép nhập thủ công (dán/tải) đoạn biên bản và đoạn chat đã được thành viên đồng ý theo Checklist đồng ý nguồn; **cấm kết nối đọc toàn bộ nhóm chat**; hiển thị cảnh báo ẩn danh/xóa dữ liệu sau phiên thử. | **Nhóm phó** (kiểm đầu vào từng phiên); **Quân** (duyệt Checklist & rà cố vấn bảo mật). | Tỷ lệ phiên có tích xác nhận phạm vi nguồn (= 100%); số ca đọc/nhập ngoài phạm vi (`M2` = 0). |
| **Khi có đầu ra AI (`W2`)** | Mọi ô hạn do AI điền bắt buộc kèm trích dẫn ngắn nguyên văn nguồn gốc; khi biên bản và chat khác nhau hoặc thiếu ngày, tự động gắn cờ nổi bật và **chặn nút "Chốt bảng"** cho tới khi nhóm phó bấm xác nhận từng dòng có cờ (chọn nguồn đúng hoặc giữ `"Hạn chưa rõ"`). | **Ba** (duy trì logic gắn trích dẫn/cờ & khóa nút chốt); **Nhóm phó** (người duyệt cuối từng dòng). | Tỷ lệ đầu ra AI thô trích đúng hạn & gắn cờ đúng (`M1`); tỷ lệ người dùng tự phát hiện và sửa đúng lỗi hạn sai (`M3`). |
| **Sau khi dùng đầu ra (`W3`)** | QA mẫu 100% bảng chốt trong giai đoạn pilot hẹp (đối chiếu với biên bản và tin nhắn trong phạm vi đã đồng ý); mở kênh báo lỗi 1 dòng cố định trên kênh nhóm; áp dụng **công tắc tạm dừng**: nếu xảy ra ≥ 1 sự cố đọc ngoài phạm vi HOẶC ≥ 2 bảng liên tiếp sai hạn nghiêm trọng, tắt ngay bước AI trích xuất (`W1`) và chuyển sang bảng thủ công. | **Bình** (QA mẫu & tổng hợp phiếu lỗi); **Ba** (R — ngắt hệ thống & sửa lỗi); **Quân** (A — quyết định tạm dừng/mở lại). | Tỷ lệ bảng phải đính chính sau chốt (`M4`); thời gian hoàn tất tạm dừng & chuyển cập nhật tay (`M6`). |

---

## 5. Lộ trình 30–60–90 ngày (T3)

Ngày 1 là ngày nhóm bắt đầu kế hoạch sau lab. Quân chốt quyết định tại mỗi mốc dựa trên bảng đo và biên bản do Ba, Bình và nhóm phó cung cấp.

| Chặng | Việc và người phụ trách | Dữ liệu xem tại mốc | Điều kiện qua mốc và việc làm nếu chưa qua |
|---|---|---|---|
| **Ngày 1–30 · Sửa và thử trên dữ liệu giả** | Ba làm chốt nguồn, cờ hạn và công tắc ngắt. Bình đo baseline làm tay và chạy thử đổi thứ tự 4–6 lượt trên hai bản. Quân xác nhận quyền dùng nguồn, chỉ định người phụ trách dữ liệu và duyệt diễn tập với Ba, nhóm phó. | Bộ 15 đầu việc chuẩn, phiếu thử `M3`, baseline `M4`–`M5`, nhật ký phạm vi và biên bản chuyển bảng tay. | Được thử hẹp khi quyền và người phụ trách đã xác nhận, có baseline `M4`–`M5`, `M1 ≥ 85%`, `M3 ≥ 75%` và cao hơn bản gốc, `M2 = 0` trên các phiên có nhật ký đầy đủ, `M6 ≤ 15 phút`. Chưa đạt thì tiếp tục dùng bảng tay cho việc thật, sửa lỗi và kiểm lại trên dữ liệu giả. |
| **Ngày 31–60 · Pilot hẹp** | Nhóm phó dùng luồng mới trong một nhóm với nguồn đã duyệt. Bình QA tất cả bảng đã chốt và tổng hợp hằng tuần. Ba theo dõi lỗi trích dẫn và cờ. Quân xử lý báo cáo sự cố. | `M1`, `M2`, `M4`, `M5` của chặng; `M3` và `M6` từ vòng thử hoặc diễn tập lại nếu đổi kiểm soát. | Khi các ngưỡng ở mục 7 đạt, tiếp tục pilot cùng phạm vi. Thiếu mẫu hoặc hụt mục tiêu thì sửa và đo lại. Có điều kiện Dừng thì chuyển sang bảng tay ngay. |
| **Ngày 61–90 · Đánh giá duy trì** | Bình kiểm tra hai kỳ hai tuần liên tiếp gần nhất có đủ cửa sổ theo dõi đính chính. Ba bàn giao cách theo dõi lỗi và ngắt AI. Quân cùng nhóm phó xác nhận người vận hành và người thay thế. | Các chỉ số của pilot trong từng kỳ, biên bản diễn tập `M6` gần nhất và phân công trực xử lý. | Chỉ đề nghị mở rộng nếu cả hai kỳ đạt mục 7, các điều kiện an toàn và phân công từ ngày 30 vẫn được duy trì và có người vận hành, người thay thế. Thiếu một điều kiện thì giữ phạm vi đã duyệt nếu vẫn an toàn, hoặc dừng theo mục 7. |

---

## 6. Khối B · Chỉ số đo lường và hành động (D1, D2)

**Quy ước.** Mẫu số bằng 0 ghi `N/A`. Chấm `M1` trên đầu ra AI thô và `M4` trên bảng đã duyệt. Với `M1`, ca rõ hạn đạt khi trả đúng hạn và có nguồn khớp. Ca mâu thuẫn hoặc thiếu nguồn đạt khi gắn đúng cờ và chưa khẳng định một hạn. Với `M4`, theo dõi đính chính trong 7 ngày sau khi chia sẻ, áp dụng cùng cửa sổ cho bảng tay và bảng pilot. Báo cả số ca và kỳ đo.

| Mã | Tên chỉ số · Cấp · Tầng | Liên kết Khối A | Công thức & Đơn vị | Baseline (hiện tại) | Target & Ngưỡng hành động | Dữ liệu đo (nguồn tái kiểm) | Owner & Hành động ngay khi xấu |
|---|---|---|---|---|---|---|---|
| **`M1`** *(Ba)* | **Tỷ lệ đầu ra AI thô đúng hạn & gắn cờ đúng**<br>• *Cấp:* Sản phẩm<br>• *Tầng:* Chất lượng/Tin cậy | `A1` | `(Số đầu việc AI thô đạt đáp án theo quy ước trên) / (Tổng số đầu việc có trong mẫu QA) × 100%`<br>• *Đơn vị:* `%` (đo trên đầu ra AI **trước khi** người sửa). | **Chưa đo** *(Day 19 phản hồi AI là kịch bản dựng sẵn, cố tình cài 1 lỗi hạn Slide chưa có cờ).*<br>**Kế hoạch đo:** Ba chấm trên bộ 15 đầu việc chuẩn (5 ca xung đột, 5 ca thiếu hạn, 5 ca rõ) lần đầu vào ngày 7, chấm lại bản chốt trước ngày 30. Trong pilot, Bình xác định đáp án từ nguồn được phép cho tất cả đầu việc hợp lệ của các ca trong kỳ, rồi Ba đối chiếu với đầu ra AI thô. | • **Target:** `≥ 85%` (vòng giả Ngày 30) và `≥ 90%` (pilot thật Ngày 60).<br>• **Chiều tốt:** Cao hơn.<br>• **Ngưỡng xấu:** `< 85%` ở Ngày 30 hoặc `< 80%` ở pilot thật. | Bảng chấm bộ ca chuẩn ẩn danh (`eval-set-log`), trường: `ma_ca`, `loai_ca`, `han_AI`, `co_AI`, `dap_an_chuan`, `dat_khong`. Tần suất: mỗi lần cập nhật logic và hằng tuần khi pilot. | **Ba:** Nếu `< 85%` ở vòng dữ liệu giả, chặn không đưa lên pilot thật; phân loại lỗi theo nhóm (xung đột vs. thiếu hạn), sửa quy tắc trích dẫn/cờ và chạy lại toàn bộ bộ ca chuẩn. Nếu trong pilot thật `< 80%`, tắt tự điền ô hạn (chỉ hiển thị trích dẫn). |
| **`M2`** *(Ba)* | **Số sự cố đọc/nhập dữ liệu ngoài phạm vi nguồn đã đồng ý**<br>• *Cấp:* Sản phẩm<br>• *Tầng:* Chất lượng/Tin cậy (An toàn) | `A2` | `Tổng số phiên có dữ liệu đầu vào hoặc trích dẫn xuất ra nằm ngoài đoạn biên bản/chat đã được xác nhận đồng ý`<br>• *Đơn vị:* `Số ca sự cố` (đếm tuyệt đối, không chia trung bình). | **Chưa đo** trên dữ liệu thật *(Day 19 dùng dữ liệu giả; chưa có cơ chế khóa nguồn nên T3 lo ngại).*<br>**Kế hoạch đo:** Quân kiểm tra 100% nhật ký nguồn ở buổi diễn tập Ngày 21–30 và sau mỗi phiên pilot thật. | • **Target:** `0 sự cố`.<br>• **Chiều tốt:** Bằng 0.<br>• **Ngưỡng xấu (Dừng ngay):** `≥ 1 sự cố`. | Nhật ký xác nhận phạm vi nguồn ẩn danh (`scope-consent-log`) + báo cáo sự cố `W3`, trường: `ma_phien`, `da_tich_dong_y`, `ngoai_pham_vi_khong`. Tần suất: 100% phiên. | **Ba (R) & Quân (A):** Nếu `≥ 1 sự cố`, **Dừng ngay lập tức** xử lý AI trong ≤ 15 phút, xóa bản nháp/log chứa đoạn ngoài phạm vi, thông báo nhóm pilot chuyển sang mẫu bảng thủ công và rà lại cơ chế khóa nguồn với cố vấn bảo mật. |
| **`M3`** *(Bình)* | **Tỷ lệ tự phát hiện hạn sai trước khi chốt**<br>• *Cấp:* Workflow<br>• *Tầng:* Hành vi | `A1` | `Số lượt người thử nhận ra hạn cài sai và sửa hoặc giữ "Hạn chưa rõ" theo đáp án ca trước khi chốt, không được điều phối gợi ý / Tổng số lượt thử có cài lỗi hạn × 100%`<br>• *Đơn vị:* `%`, ghi kèm số lượt. | **Chưa đo chuẩn** (Day 19: 0/3 phiếu ghi nhận phát hiện, chỉ là tín hiệu).<br>**Kế hoạch:** Bình thử 4–6 lượt trên bản gốc và bản cải tiến, đổi thứ tự, Ngày 8–20. | • **Target:** `≥ 75%` trên bản cải tiến và cao hơn bản gốc.<br>• **Chiều tốt:** Cao hơn.<br>• **Ngưỡng xấu:** `< 75%`. | Phiếu thử và video màn hình: `ma_luot`, `thu_tu_ban`, `han_chot_cuoi`, `co_mo_nguon`, `co_nhan_ra_loi`, `co_goi_y`. Mỗi lượt. | **Bình** ghi; **Ba** sửa cách hiện trích dẫn và cờ, thử lại; chưa đưa vào dùng thật. |
| **`M4`** *(Bình)* | **Tỷ lệ bảng phải đính chính sau chốt**<br>• *Cấp:* Workflow<br>• *Tầng:* Chất lượng | `A1`, `A2` | `Số bảng đã chốt có ít nhất 1 lần sửa người nhận hoặc hạn do ghi sai / Tổng số bảng đã chốt × 100%`<br>• *Đơn vị:* `%`, ghi kèm số bảng. Đổi hạn do nhóm thỏa thuận lại thì không tính. | **Chưa đo.**<br>**Kế hoạch:** Bình lấy ít nhất 3 bảng làm tay chia sẻ trong ngày 1–23 và theo dõi đính chính trong 7 ngày sau chia sẻ để chốt baseline ngày 30. | • **Target:** `≤ 10%` và không cao hơn baseline.<br>• **Chiều tốt:** Thấp hơn.<br>• **Ngưỡng xấu:** `> 10%` hoặc cao hơn baseline thì Sửa; `> 20%` thì rà toàn bộ ca lỗi; 2 bảng liên tiếp sai hạn nghiêm trọng thì Dừng. | Phiếu báo lỗi và đối chiếu 100% bảng với biên bản, tin nhắn: `ma_bang`, `dong_sai`, `loai_loi`, `gio_sua`. Tổng hợp hằng tuần. | **Bình** ghi lỗi trong 24 giờ; **Ba** sửa. Nếu 2 bảng liên tiếp sai hạn nghiêm trọng, tắt trích xuất, chuyển bảng tay. |
| **`M5`** *(Bình)* | **Thời gian chốt một bảng việc**<br>• *Cấp:* Workflow<br>• *Tầng:* Năng suất | `A1` | `Trung vị thời gian từ lúc nhóm phó mở biên bản, chat đến lúc bấm chốt và chia sẻ bảng`<br>• *Đơn vị:* phút, gồm cả bước dán nguồn. | **Chưa đo.**<br>**Kế hoạch:** Bình bấm giờ ít nhất 3 ca làm tay, cùng kiểu dữ liệu, Ngày 8–20. | • **Target:** `≤ 80%` thời gian làm tay.<br>• **Chiều tốt:** Thấp hơn.<br>• **Ngưỡng xấu:** `> 80%` thời gian làm tay thì Sửa. | Video màn hình hoặc phiếu bấm giờ: `ma_ca`, `cach_lam`, `bat_dau`, `ket_thuc`. Mỗi ca. | **Bình** tìm bước tốn giờ; **Ba** bớt thao tác thừa. Không bỏ bước duyệt dòng có cờ để lấy tốc độ. |
| **`M6`** *(Bình)* | **Thời gian tạm dừng AI và chuyển sang bảng tay**<br>• *Cấp:* Workflow<br>• *Tầng:* Chất lượng/Tin cậy | `A2` | `Thời điểm ghim bảng tay − Thời điểm báo sự cố`<br>• *Đơn vị:* phút, ghi từng lần, xét lần lâu nhất. | **Chưa đo** (chưa diễn tập).<br>**Kế hoạch:** diễn tập trên dữ liệu giả, Ngày 21–30. | • **Target:** `≤ 15 phút`.<br>• **Chiều tốt:** Thấp hơn.<br>• **Ngưỡng xấu:** `> 15 phút`. | Biên bản diễn tập và giờ tin nhắn trên kênh nhóm: `ma_su_co`, `gio_bao`, `gio_ghim`. Mỗi lần. | **Ba (R), Quân (A)**; **Bình** ghi giờ. Nếu quá 15 phút, chưa thử dữ liệu thật: chuẩn bị sẵn mẫu bảng, chỉ định người thay, diễn tập lại. |

---

## 7. Luật quyết định: Tiếp tục · Sửa · Dừng (D3)

Xét theo thứ tự **Dừng → Sửa → Tiếp tục**. Quân xử lý sự cố ngay khi nhận báo cáo. Bình tổng hợp số hằng tuần và tại các mốc 30, 60, 90. Khi quyết định tiếp tục pilot, kỳ so sánh cần có ít nhất 3 bảng đã chốt và đủ 7 ngày theo dõi đính chính trên mỗi bảng, baseline cùng loại ca, và nhật ký phạm vi đầy đủ. Ở mốc ngày 90, xét riêng hai kỳ hai tuần liên tiếp gần nhất đã có đủ thời gian theo dõi đính chính. Sự cố an toàn trong các ca mới hơn vẫn được xét ngay. Mẫu này phục vụ quyết định pilot hẹp, với mức độ chắc chắn còn giới hạn.

| Quyết định | Điều kiện | Hành động và kiểm lại |
|---|---|---|
| **Dừng** | `M2 ≥ 1` ở bất kỳ phiên nào hoặc có 2 bảng liên tiếp sai hạn nghiêm trọng. Hạn sai nghiêm trọng là hạn đã chốt khiến một việc trễ cam kết hoặc làm tắc việc phụ thuộc đã được nhóm xác nhận. Khi nghi ngờ đọc ngoài phạm vi, tạm ngắt ngay để xác minh. | Ba ngắt trích xuất AI, Quân thông báo dừng và nhóm phó ghim bảng tay trong vòng 15 phút tính từ lúc báo. Bình lưu thời điểm và kết quả QA. Trước khi mở lại, Quân duyệt bản sửa, kiểm lại nguyên nhân sự cố trên ca giả và xác nhận lại các điều kiện ngày 30. |
| **Sửa** | Chưa qua mốc ngày 30, còn thiếu dữ liệu hoặc quyền, hoặc pilot có `M1 < 90%`, `M4 > 10%` hay cao hơn baseline, hoặc `M5 > 80%` thời gian làm tay. `M3` và `M6` phải được kiểm lại nếu thay đổi bước duyệt hoặc cơ chế tạm dừng. | Hiện tại Ba sửa nguồn và cờ hạn, Bình đo baseline, Quân chốt quyền và diễn tập ở ngày 30. Trong pilot, nếu `M1 < 80%` thì Ba tắt tự điền hạn và chỉ hiện nguồn để người duyệt. Nếu `80% ≤ M1 < 90%`, sửa lỗi và giữ phạm vi thử đã duyệt. Nếu `M4 > 20%`, Bình rà toàn bộ ca lỗi trong kỳ và Ba sửa trước vòng tiếp theo. Bình kiểm lại ở kỳ đo kế tiếp. Giữ bước đối chiếu dù tốc độ chưa đạt. |
| **Tiếp tục** | Ngày 30 đạt các điều kiện ở mục 5 thì bắt đầu pilot hẹp. Trong pilot, cần đủ dữ liệu, `M2 = 0`, không có tình huống buộc dừng, `M1 ≥ 90%`, `M4 ≤ 10%` và không cao hơn baseline, `M5 ≤ 80%` thời gian làm tay. Đồng thời giữ điều kiện `M3` và `M6` đã kiểm tại ngày 30 sau các thay đổi liên quan. | Quân cho tiếp tục trong phạm vi đã duyệt. Bình kiểm lại hằng tuần. Chỉ đề nghị mở rộng ở ngày 90 khi đạt điều kiện về hai kỳ liên tiếp và người vận hành ở mục 5. |

**Khi chỉ số trái chiều.** Sự cố phạm vi và lỗi hạn nghiêm trọng được xét trước. Nếu chưa có sự cố buộc dừng nhưng bảng nhanh hơn và tỷ lệ đính chính tăng quá ngưỡng, chọn **Sửa** và kiểm lại chất lượng trước khi xét tốc độ.
