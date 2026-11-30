# Giải thích từng bảng trong tài liệu kiểm chứng kiến trúc

Đọc song song với [05_kiem_chung.md](05_kiem_chung.md). Các ví dụ dùng hệ thống xử lý đơn hàng, tồn kho, giao hàng, thanh toán và đối soát của dự án. Mục 1 đến 5 dưới đây đi theo đúng thứ tự file chính.

Trong các bảng, `k` là nghìn, `s` là giây, `h` là giờ. Ví dụ, `500k` trong số tiền là 500.000 đồng và `10k orders` là 10.000 đơn. Ký hiệu `<` là nhỏ hơn, `≤` là nhỏ hơn hoặc bằng, `≥` là lớn hơn hoặc bằng. `QR` (Quick Response) là loại mã khách quét để thanh toán. `API` (Application Programming Interface) là giao diện phần mềm dùng để gọi chức năng. `HTTP` (Hypertext Transfer Protocol) là giao thức dùng để gửi yêu cầu và trả phản hồi trong các ví dụ API.

Ví dụ, một thông báo thanh toán đến 10 lần có thể làm hệ thống ghi tiền trùng (**R-02**). Nhóm đặt tiêu chí chỉ có một dòng ghi tiền có hiệu lực (**QA-02**), sau đó mô tả cách gửi 10 thông báo và kiểm tra kết quả (**TC-02**). Ma trận truy vết nối bài kiểm thử này với yêu cầu chống ghi trùng (**NFR-03**) và quyết định dùng Inbox (**ADR-03**).

## 1. Risk register — Danh sách rủi ro

### Cách đọc từng cột

| Cột | Ý nghĩa |
|---|---|
| ID | Mã để nhắc lại đúng rủi ro. `R-01` là rủi ro số 01. |
| Rủi ro / trigger | **Rủi ro** là kết quả xấu có thể xảy ra. **Trigger** là điều kiện làm rủi ro phát sinh. Ví dụ, việc hai khách cùng đặt khi chỉ còn một áo là trigger. Việc cả hai đơn cùng giữ được chiếc áo đó là rủi ro. |
| P (Probability) | Khả năng xảy ra, chấm từ 1 (rất hiếm) đến 5 (rất thường xuyên). |
| I (Impact) | Mức ảnh hưởng nếu xảy ra, chấm từ 1 (nhỏ) đến 5 (rất nghiêm trọng). |
| Score | Điểm trước kiểm soát, tính bằng `P × I`. Ví dụ, `4 × 5 = 20`. Điểm cao hơn thường được ưu tiên xử lý trước. |
| Prevent / Detect / Recover | **Prevent** là biện pháp ngăn hoặc giảm khả năng sai. **Detect** là cách nhận ra sai lệch hay dấu hiệu bất thường. **Recover** là cách khôi phục hoạt động hoặc xử lý hậu quả. Một biện pháp có thể phục vụ nhiều mục đích. |
| Owner | Vai trò, nhóm hoặc miền chức năng chịu trách nhiệm theo dõi và phối hợp xử lý. Ví dụ, `Inventory` phụ trách tồn kho, `Integration` phụ trách tích hợp với đối tác. |
| Residual | Điểm rủi ro còn lại *dự kiến* sau kiểm soát. File 05 chỉ ghi điểm cuối, chưa ghi riêng P và I sau kiểm soát. Ví dụ, Residual = 6 nghĩa là 6 điểm trên thang đang dùng. |

File chính gộp rủi ro và trigger vào cùng một cột, đồng thời liệt kê các biện pháp trong cùng một ô. Phần dưới diễn giải trigger và phân loại biện pháp theo tác dụng. Những biện pháp được nêu như ví dụ bổ sung dùng để giải thích cách xử lý.

### R-01 — Hai đơn cùng giữ lượng tồn cuối

- **Trigger và hậu quả.** Hai đơn yêu cầu giữ cùng một SKU (mã mặt hàng hoặc biến thể, ví dụ áo xanh size M) gần như đồng thời. Nếu cả hai cùng được duyệt khi hàng chỉ đủ cho một đơn, shop nhận đơn vượt tồn.
- **Prevent.** `Atomic reservation` gom việc giảm số còn bán, tạo giữ chỗ và ghi lịch sử vào một giao dịch cơ sở dữ liệu. Chỉ giữ nếu số khả dụng còn đủ. `Unique key` giới hạn một bản ghi giữ chỗ cho mỗi cặp đơn và SKU, giúp chống ghi trùng cho cùng đơn.
- **Detect.** `Concurrency test` gửi yêu cầu đồng thời rồi kiểm tra số giữ thành công và số dư. Xem TC-03.
- **Recover.** `Release timeout` trả hàng đang giữ về tồn khả dụng khi việc giữ hết hạn, chẳng hạn khách chưa trả QR đúng hạn.
- **Điểm và phụ trách.** Kho (`Inventory`) theo dõi. P = 4, I = 5, Score = 20, Residual = 6.

### R-02 — Webhook thanh toán hoặc vận chuyển bị gửi lặp

- **Trigger và hậu quả.** Đơn vị QR hoặc đơn vị vận chuyển (ĐVVC) gửi lại một webhook, tức thông báo tự động gọi vào hệ thống shop. Điều này có thể xảy ra khi đối tác chờ phản hồi quá lâu. Nếu xử lý mỗi lần như một sự kiện mới, shop có thể ghi tiền hoặc trạng thái trùng.
- **Prevent.** `Inbox` lưu sự kiện đến. Khóa duy nhất theo nguồn và mã sự kiện dùng để nhận ra thông báo trùng. `Idempotent handler` là bộ xử lý cho phép nhận lại cùng sự kiện mà tác dụng nghiệp vụ chỉ xảy ra một lần.
- **Detect.** `Audit` là nhật ký cho biết sự kiện nào được nhận, lúc nào và có bị gửi lặp không. Hệ thống có thể lưu các lần nhận hoặc đếm số lần trùng.
- **Recover.** `Replay an toàn` là chạy lại sự kiện đã lưu sau khi xử lý lỗi. Với sự kiện đã xử lý thành công, việc chạy lại giữ nguyên kết quả nghiệp vụ.
- **Điểm và phụ trách.** Tích hợp (`Integration`) theo dõi. P = 5, I = 5, Score = 25, Residual = 5.

### R-03 — Webhook giả mạo hoặc dữ liệu thông báo bị sửa

- **Trigger và hậu quả.** Điểm nhận webhook nhận thông báo không xác thực được nguồn gửi hoặc nội dung. `Payload` là phần dữ liệu gửi kèm, ví dụ mã đơn, số tiền và trạng thái. Nếu hệ thống chấp nhận thông báo sai, đơn có thể bị ghi là đã thanh toán khi chưa đủ căn cứ.
- **Prevent.** `TLS` (Transport Layer Security) bảo vệ dữ liệu trên đường truyền. `Signature` là chữ ký dùng để kiểm tra thông báo theo cơ chế do đối tác quy định. `Token` là thông tin xác thực nếu đối tác dùng cơ chế đó. `Timestamp` là dấu thời gian, còn `replay window` là khoảng thời gian chấp nhận thông báo. `Rate limit` giới hạn số yêu cầu trong một khoảng thời gian. `Secret rotation` là thay khóa bí mật dùng cho xác thực.
- **Detect và Recover.** Ví dụ phát hiện qua nhật ký xác thực thất bại. Khi có nghi ngờ về khóa bí mật, nhóm có thể thu hồi, thay khóa và kiểm tra giao dịch liên quan. Hàng R-03 chưa nêu riêng quy trình xử lý sự cố.
- **Điểm và phụ trách.** Bảo mật/IT (`Security/IT`) theo dõi. P = 3, I = 5, Score = 15, Residual = 6.

### R-04 — Thông báo bị mất hoặc đến sai thứ tự

- **Trigger và hậu quả.** Mạng gián đoạn, đối tác gửi lại hoặc các luồng xử lý chạy lệch nhịp. Shop có thể bỏ lỡ một trạng thái hoặc nhận `PICKED_UP` (đã lấy hàng) sau `DELIVERED` (đã giao).
- **Prevent.** `Outbox` ghi bền việc cần gửi đi. `Inbox` ghi bền thông báo đã nhận. `State transition guard` là quy tắc chỉ cho phép chuyển trạng thái hợp lệ, chẳng hạn giữ nguyên `DELIVERED` khi nhận thông báo lấy hàng cũ.
- **Detect.** `Polling reconciliation` là chủ động hỏi lại trạng thái từ đối tác để tìm cập nhật bị thiếu hoặc sai khác.
- **Recover.** Đồng bộ lại khi có thông tin xác nhận. Chuyển trường hợp chưa rõ vào `manual queue`, tức danh sách chờ nhân viên xác minh.
- **Điểm và phụ trách.** Tích hợp (`Integration`) theo dõi. P = 4, I = 4, Score = 16, Residual = 8.

### R-05 — Nhận hàng hoàn lặp hoặc cho bán trước khi kiểm chất lượng

- **Trigger và hậu quả.** Kho quét một kiện nhiều lần hoặc hệ thống đưa hàng hoàn vào tồn có thể bán trước khi kiểm. `RTO` (Return to Origin) là chuyển hoàn do giao thất bại. `Return` ở đây là khách trả hàng sau khi đã nhận. `QC` (Quality Control) là kiểm tra chất lượng.
- **Prevent.** Nhận diện duy nhất thao tác nhận hàng theo hồ sơ hoàn, dòng hàng và loại biến động phù hợp. `Tracking` là mã theo dõi vận đơn, `RMA` (Return Merchandise Authorization) là mã hoặc hồ sơ đổi trả. Hàng thực nhận vào trạng thái chờ QC. Hàng cần cách ly được giữ ở `quarantine` để tránh bị bán.
- **Detect.** `StockEntry` là một dòng biến động tồn. Cơ chế `append-only` giữ lịch sử bằng cách chỉ thêm dòng. Có thể đối chiếu lịch sử với hàng thực tế để nhận ra lượt ghi thừa.
- **Recover.** Nếu đã ghi sai, ví dụ xử lý là ghi dòng điều chỉnh có tham chiếu và đưa hàng cần kiểm lại về trạng thái phù hợp.
- **Điểm và phụ trách.** Kho (`Warehouse`) theo dõi. P = 4, I = 5, Score = 20, Residual = 6.

### R-06 — Thiếu tiền COD, bù trừ nhầm hoặc sai hóa đơn vận chuyển

- **Trigger và hậu quả.** Bảng kê và sao kê ngân hàng chênh nhau hoặc hóa đơn tính sai phí. `COD` (Cash on Delivery) là tiền thu hộ khi giao. `Remittance` là khoản ĐVVC chuyển về shop. `Gross` là số tiền trước khấu trừ. `Net-off` là bù trừ hai khoản.
- **Prevent.** Theo chính sách của dự án, ghi riêng tiền COD và phí shop trả ĐVVC. Phí giao khách trả trong tổng đơn cũng là một khoản khác với hóa đơn phí của ĐVVC.
- **Detect.** So số tiền theo đơn, số ĐVVC báo đã thu và số thực vào tài khoản shop. Kiểm hóa đơn (`carrier invoice`) riêng theo vận đơn và biểu phí. Ví dụ, đã thu đủ 500.000 đồng mà chỉ chuyển 480.000 đồng thì thiếu 20.000 đồng COD, dù hóa đơn phí cũng là 20.000 đồng.
- **Recover.** Mở `case`, tức hồ sơ xử lý chênh lệch, rồi giao kế toán xác minh. `Aging` cho biết hồ sơ hoặc khoản nợ đã tồn tại bao lâu. Hồ sơ được xử lý dựa trên chứng từ chuyển bù hoặc điều chỉnh được phê duyệt.
- **Điểm và phụ trách.** Kế toán (`Accountant`) theo dõi. P = 4, I = 5, Score = 20, Residual = 8.

### R-07 — Lộ thông tin cá nhân hoặc dùng chức năng vượt quyền

- **Trigger và hậu quả.** Người dùng yêu cầu dữ liệu hoặc chức năng nằm ngoài quyền được cấp, hoặc nhật ký ghi quá nhiều thông tin nhạy cảm. `PII` (Personally Identifiable Information) gồm dữ liệu nhận diện cá nhân như tên, số điện thoại và địa chỉ.
- **Prevent.** `RBAC` (Role-Based Access Control) cấp quyền theo vai trò. `Least data` giới hạn dữ liệu ở mức cần thiết. `Mask log` che bớt giá trị nhạy cảm trong nhật ký.
- **Detect.** `BOLA` (Broken Object Level Authorization) là lỗi kiểm tra quyền trên từng đối tượng, ví dụ hệ thống cho phép xem một đơn hàng ngoài phạm vi. `BFLA` (Broken Function Level Authorization) là lỗi kiểm tra quyền dùng chức năng, ví dụ hệ thống cho vai trò CSKH thực hiện điều chỉnh tiền. Các kiểm thử quyền và `audit access` giúp kiểm tra hai lớp quyền và xem lại lịch sử truy cập.
- **Recover.** Hàng R-07 chưa nêu riêng quy trình phục hồi. Ví dụ xử lý là thu hồi quyền liên quan và dùng audit để xác định phạm vi ảnh hưởng.
- **Điểm và phụ trách.** Bộ phận IT theo dõi. P = 3, I = 5, Score = 15, Residual = 6.

### R-08 — Sự cố cơ sở dữ liệu hoặc máy ảo

- **Trigger và hậu quả.** DB (Database), VM (Virtual Machine) hoặc nơi lưu trữ gặp sự cố, làm ứng dụng gián đoạn hoặc mất bản ghi.
- **Giảm thiệt hại.** `Backup` hằng ngày tạo bản sao để khôi phục. `Transaction log` ghi thay đổi của cơ sở dữ liệu và có thể hỗ trợ khôi phục, tùy cấu hình lưu và sử dụng nhật ký.
- **Detect.** `Health check` kiểm tra dịch vụ và kết nối tới cơ sở dữ liệu.
- **Recover.** `Restore drill` là diễn tập phục hồi từ bản sao rồi kiểm tra ứng dụng và dữ liệu. `RPO` (Recovery Point Objective) ≤ 24 giờ là lượng dữ liệu tối đa có thể mất tính theo thời gian, từ mốc dữ liệu khôi phục được đến lúc sự cố. `RTO` (Recovery Time Objective) ≤ 4 giờ là thời gian mục tiêu để khôi phục dịch vụ. Chữ RTO tại dòng này chỉ mục tiêu phục hồi, còn R-05 dùng RTO cho hàng chuyển hoàn.
- **Điểm và phụ trách.** Bộ phận IT theo dõi. P = 2, I = 5, Score = 10, Residual = 6.

File 05 yêu cầu `sponsor` (người bảo trợ hoặc người có thẩm quyền chấp nhận rủi ro của dự án) chấp nhận rủi ro còn lại ở R-04 và R-06. Prototype dùng đối tác giả lập, nên các sai khác khi trao đổi dữ liệu và đối soát với đối tác thật vẫn cần được kiểm chứng.

## 2. Quality attribute scenarios — Tình huống kiểm tra chất lượng

| Cột | Câu hỏi cần trả lời |
|---|---|
| ID | Mã tình huống nào? Các mã `QA-01` đến `QA-08` dùng để gọi tên từng kịch bản. |
| Source / Stimulus | Ai hoặc thành phần nào tạo tác động (source), và tác động cụ thể là gì (stimulus)? Ví dụ, ĐVVC là nguồn, còn API ĐVVC trả lỗi ba lần là tác động. |
| Environment | Hệ thống đang ở điều kiện nào khi chịu tác động, ví dụ tải bình thường, nhiều yêu cầu đồng thời hoặc đối tác gián đoạn? |
| Response | Hệ thống phải làm gì sau tác động? |
| Measure | Quan sát hoặc đo điều gì để kết luận đạt? |
| Proof | Thu bằng chứng bằng bài kiểm thử hay báo cáo nào? Một mã TC chỉ đến bài kiểm thử dự kiến. Kết quả thực tế cần được ghi khi chạy. |

| Mã | Nguồn, tác động và điều kiện | Phản ứng cần có | Kiểm tra và bằng chứng |
|---|---|---|---|
| QA-01 | 50 người dùng giả lập tra cứu đơn khi dữ liệu có 10.000 đơn và tải ở mức kịch bản quy định. | API trả đúng dữ liệu theo quyền. | `p95` là phân vị thứ 95 của thời gian phản hồi. Với `p95 < 2s`, có thể hình dung khoảng 95 trên 100 lượt tra cứu được trả lời trong dưới hai giây. Tỷ lệ lỗi dưới 1%. Bằng chứng là báo cáo kiểm thử tải từ k6 hoặc JMeter. |
| QA-02 | Đơn vị QR gửi cùng callback 10 lần khi hệ thống hoạt động bình thường. Callback là thông báo đối tác gửi về. | Tạo một `PaymentEntry` có hiệu lực, tức một dòng ghi nhận tiền. Lịch sử tiếp nhận có thể ghi từng lần gửi hoặc một bản ghi kèm số lần trùng. | Đếm đúng một dòng có hiệu lực. Xem TC-02. |
| QA-03 | 20 yêu cầu đồng thời giữ cùng SKU đang còn 5 sản phẩm. Mỗi yêu cầu giữ một sản phẩm. | 5 yêu cầu thành công và 15 yêu cầu nhận kết quả hết hàng. | Số còn bán (`available`) không âm và không có bản ghi giữ chỗ trùng. Xem TC-03. |
| QA-04 | API của ĐVVC tạm thời trả ba lỗi nhóm HTTP `5xx` (lỗi phía máy chủ). | Outbox giữ yêu cầu và tiến trình nền thử gửi lại sau lỗi. | Có đúng một vận đơn phía ĐVVC. Lần gửi đầu thất bại và hệ thống thử lại ba lần, thành công ở lần gửi thứ tư. Xem TC-04. |
| QA-05 | Khi đối soát, ĐVVC báo thu 500.000 đồng, shop nhận 480.000 đồng và có hóa đơn phí riêng 20.000 đồng. | Mở hồ sơ thiếu 20.000 đồng COD. Hóa đơn đi qua luồng kiểm và thanh toán riêng. | Hồ sơ có người phụ trách, số tiền và mã tham chiếu tới nguồn dữ liệu (`source refs`) như bảng kê, vận đơn hoặc giao dịch ngân hàng. Xem TC-05. |
| QA-06 | Kho quét cùng mã kiện chuyển hoàn hai lần trong lúc tiếp nhận hàng về. | Lần hai trả kết quả trùng hoặc `no-op`, nghĩa là không tạo thay đổi nghiệp vụ mới. | Chỉ có một lần ghi nhận hàng về chờ QC. Xem TC-06. |
| QA-07 | Nhân viên CSKH (chăm sóc khách hàng) đã đăng nhập nhưng gọi điểm API điều chỉnh ngoài quyền. | Từ chối và ghi nhật ký. | HTTP `403 Forbidden` và sổ ghi nhận (`ledger`) không đổi. Xem TC-07. |
| QA-08 | Nhóm dùng bản backup gần nhất trong buổi diễn tập phục hồi. | Ứng dụng đọc lại được đơn và các sổ tiền, tồn. | Mục tiêu RPO ≤ 24 giờ và RTO ≤ 4 giờ. TC-08 mô tả cách kiểm dữ liệu. Cần ghi thêm mốc dữ liệu phục hồi được và thời gian khôi phục để đối chiếu hai mục tiêu. |

## 3. Test cases — Các trường hợp kiểm thử

Mỗi dòng có mã `TC` (Test Case). **Given** là dữ liệu và trạng thái cần chuẩn bị. **When** là thao tác thực hiện. **Then** là kết quả mong đợi dùng để đối chiếu với kết quả chạy.

| Mã | Given — Cho trước | When — Khi thực hiện | Then — Kết quả cần kiểm tra |
|---|---|---|---|
| TC-01 — Happy QR | Kho có 10 sản phẩm có thể bán, tiền hàng 280.000 đồng và phí giao khách trả 20.000 đồng. `Happy path` là luồng thuận lợi. | Tạo `QR intent`, tức yêu cầu thanh toán cho đơn 300.000 đồng. Nhận callback hợp lệ rồi giao hàng. | Ghi `PAID` (đã thanh toán) 300.000 đồng. Phí QR bằng 0 theo giả định dự án và số COD của vận đơn bằng 0. `Commit` xác nhận lượng đã giữ dùng cho đơn. Các mã đơn, thanh toán, giữ chỗ và vận đơn truy về cùng đơn hàng. |
| TC-02 — Duplicate payment | Thanh toán ở `PENDING` (đang chờ). | Gửi cùng `external_event_id`, tức mã sự kiện do đối tác cấp, 10 lần. | Một dòng ghi nhận `PAID`. Các lần sau trả `200/no-op` theo kịch bản, tức xác nhận đã tiếp nhận qua HTTP và giữ nguyên dữ liệu nghiệp vụ. Có dấu vết sự kiện lặp. |
| TC-03 — Oversell | Tồn khả dụng bằng 5. `Oversell` là bán vượt tồn. | Gửi 20 yêu cầu song song, mỗi yêu cầu cần một sản phẩm. | 5 thành công và 15 bị từ chối do xung đột với số tồn hiện tại. `Balance invariant` là quy tắc số dư luôn đúng, ví dụ tồn khả dụng không âm và số chuyển sang giữ chỗ khớp với số giảm khỏi tồn khả dụng. |
| TC-04 — Outbox recovery | `Carrier mock` là ĐVVC giả lập được cấu hình trả lỗi cho ba lần gửi đầu. | Worker (tiến trình xử lý nền) đọc Outbox và `retry` (thử lại). | Lần gửi thứ tư thành công. Chỉ có một `shipment` (vận đơn) phía ĐVVC cho yêu cầu này. |
| TC-05 — COD gross và hóa đơn riêng | Đơn và bảng kê đều ghi 500.000 đồng, ngân hàng ghi có 480.000 đồng và hóa đơn dịch vụ riêng là 20.000 đồng. | Chạy đối soát. | Mở `MISSING_REMITTANCE_20K`, mã hồ sơ thiếu 20.000 đồng COD trong bài test. Hóa đơn được kiểm (`verify`) và thanh toán (`pay`) theo luồng riêng. |
| TC-06 — RTO duplicate | Vận đơn ở trạng thái `RETURNED` (đã chuyển hoàn). | Nhân viên kho quét cùng mã vận đơn hai lần. | Một `RETURN_TO_QC` ghi nhận hàng thật đã về và chờ kiểm. Chỉ sau khi QC đạt mới thêm một `RESTOCK`, tức tăng lại tồn có thể bán. |
| TC-07 — Authorization | Người dùng đã đăng nhập, vai trò `CS` là CSKH. | Gọi `POST adjustment`, tức gửi yêu cầu tạo một điều chỉnh nghiệp vụ qua API. | Trả 403, sổ nghiệp vụ không thay đổi và nhật ký bảo mật ghi người dùng cùng hành động đã thử. |
| TC-08 — Backup restore | Có bản backup demo. | Phục hồi vào cơ sở dữ liệu sạch. | Đếm số bản ghi `Order` (đơn), `StockEntry` (biến động tồn) và `PaymentEntry` (biến động tiền). So `checksum` (dấu kiểm tra nội dung) với dữ liệu tham chiếu ở thời điểm sao lưu. Cần kiểm cả số lượng lẫn nội dung. |
| TC-09 — Out-of-order shipment | Vận đơn đang `IN_TRANSIT` (đang vận chuyển). | Nhận `DELIVERED` (đã giao), sau đó mới nhận sự kiện `PICKED_UP` (đã lấy hàng) cũ. | Giữ `DELIVERED`. Lưu sự kiện đến muộn để truy vết. Trạng thái không lùi về khâu trước. |
| TC-10 — QR timeout race | Hẹn giờ hết hạn và callback xác nhận tiền đến gần như đồng thời. | Hai `handler` (bộ xử lý) cùng thử chuyển trạng thái. | Khóa cơ sở dữ liệu bảo đảm chỉ một bên được đổi từ trạng thái đang chờ. Nếu xác nhận tiền thắng, tiếp tục giữ hàng cho đơn. Nếu hết hạn thắng, giải phóng giữ chỗ và đưa khoản tiền đến muộn vào hồ sơ xác minh hoặc xử lý hoàn tiền theo chính sách. |

## 4. Traceability matrix — Ma trận truy vết

### Cách đọc từng cột và mã

| Cột | Ý nghĩa |
|---|---|
| Requirement | Mã yêu cầu. `FR` (Functional Requirement) là việc hệ thống phải làm. `NFR` (Non-functional Requirement) là chất lượng hoặc ràng buộc phải đạt. `REQ-COD` là yêu cầu bắt buộc của biến thể COD. `EXT` là phần mở rộng như QR và đổi trả sau giao. |
| Goal | `G` (Goal) là mục tiêu nghiệp vụ được phục vụ. Một yêu cầu có thể góp phần vào nhiều mục tiêu. |
| ArchiMate Business/Application | Phần bên trái nêu quy trình hoặc vai trò nghiệp vụ. Phần bên phải nêu phần mềm, dữ liệu hoặc cách tổ chức hỗ trợ. `P2 / Inventory Service` nghĩa là quy trình P2 dùng dịch vụ quản lý tồn kho. |
| BPMN/API | BPMN (Business Process Model and Notation) thể hiện luồng công việc. API là điểm gọi chức năng. Ví dụ, Reservations API là giao diện dùng để yêu cầu giữ hàng. |
| ADR | Architecture Decision Record, hồ sơ ghi quyết định kiến trúc và lý do lựa chọn. |
| Test | Mã bài kiểm thử hoặc bằng chứng dự kiến. `Fixture` là bộ dữ liệu mẫu có kết quả mong đợi để đối chiếu khi chạy. `Dependency test` là phép kiểm tra quy tắc phụ thuộc giữa các phân hệ. |

| Các mã liên quan | Nội dung |
|---|---|
| G-01 đến G-06 | G-01 quản lý đơn thống nhất, G-02 cải thiện đối soát COD, G-03 quản lý hàng hoàn, G-04 giữ tồn chính xác, G-05 truy vết được, G-06 dễ thêm đối tác. |
| P1 đến P6 | P1 tiếp nhận và xác nhận đơn, P2 giữ và chuẩn bị hàng, P3 thu hoặc xác nhận thanh toán, P4 giao hàng và xử lý thất bại, P5 đổi/trả và QC, P6 đối soát và chốt kỳ. |
| BPMN-01 đến BPMN-03 | BPMN-01 đặt hàng, thanh toán và giao. BPMN-02 giao thất bại, chuyển hoàn và đổi/trả. BPMN-03 đối soát COD/QR và xử lý chênh lệch. |
| ADR-01 đến ADR-04 | ADR-01 chọn ứng dụng nguyên khối có phân hệ và ranh giới dữ liệu. ADR-02 chọn cách giữ hàng và ghi lịch sử tồn. ADR-03 chọn cách gửi, nhận, thử lại và chống trùng thông điệp đối tác. ADR-04 chọn cách lưu và đối soát tiền, tách hóa đơn phí. |

Tra định nghĩa đầy đủ trong [TOGAF](../01_togaf_chuan_hoa.md), [ArchiMate](../02_archimate_chuan_hoa/02_archimate_chuan_hoa.md), [BPMN](../03_bpmn/03_bpmn.md) và [ADR](../04_adr.md).

### Giải thích từng hàng

| Yêu cầu | Các cột nối với nhau như thế nào? | Bằng chứng kiểm phần nào? |
|---|---|---|
| FR-01 — Tạo và theo dõi đơn | G-01/G-05 cần một hồ sơ đơn thống nhất có lịch sử. P1 dùng Order Management trong BPMN-01, qua Orders API. ADR-01 giao dữ liệu đơn cho phân hệ Order. | TC-01 đi qua một đơn QR từ đặt đến giao và kiểm liên kết mã. |
| FR-02 — Kiểm tra và giữ hàng | G-04 cần số tồn chính xác. P2 dùng Inventory Service qua Reservations API trong BPMN-01. ADR-02 quy định cách giữ hàng trong một giao dịch. | TC-03 kiểm tranh chấp tồn, TC-10 kiểm giữ hoặc giải phóng hàng khi QR sát hạn. |
| FR-03 — Chọn COD hoặc QR | G-01 cần thống nhất tổng tiền. P1/P3 dùng Order và Payment, qua phần checkout trong BPMN-01. ADR-01 giải thích cách chia trách nhiệm các phân hệ. | TC-01 kiểm nhánh QR đúng tổng tiền và vận đơn có COD bằng 0. Nhánh khách chọn trả COD cần bằng chứng riêng nếu muốn xác nhận đầy đủ cả hai nhánh. |
| FR-04 — Tạo và theo dõi vận đơn | G-01/G-06 cần tạo vận đơn theo đơn và kết nối qua bộ chuyển đổi đối tác. P2/P4 dùng Shipping và Carrier Adapter, qua BPMN-01 và Shipments API. ADR-03 quy định cách lưu và gửi lại yêu cầu. | TC-04 kiểm tạo đúng một vận đơn sau khi thử lại. |
| FR-05 — Ghi kết quả lần giao | G-03/G-05 cần biết đơn giao được hay thất bại và có thể truy lại. P4 dùng Carrier Adapter nhận webhook trong BPMN-01/02 theo ADR-03. | TC-04 kiểm phần gửi yêu cầu tạo vận đơn. TC-09 kiểm trạng thái khi nhận sự kiện muộn. Hai test này kiểm một phần yêu cầu. |
| FR-06 — Giao lại và chuyển hoàn | G-03 cần quản lý kiện giao thất bại. P4/P5 dùng Shipping và Return trong BPMN-02. ADR-03 chi phối thông báo vận chuyển. | TC-06 kiểm tiếp nhận kiện hoàn, TC-09 kiểm thứ tự trạng thái. Chính sách giao lại cần kịch bản tương ứng để kiểm đầy đủ. |
| FR-07 — Nhận, kiểm và cập nhật tồn hàng hoàn | G-03/G-04 cần biết kiện nào quay về và khi nào hàng bán lại được. P5 dùng Return và Inventory qua Returns/QC API trong BPMN-02. ADR-02 bảo vệ lịch sử và số dư tồn. | TC-06 kiểm quét trùng và chỉ nhập lại hàng bán được sau QC. |
| FR-08 — Đối soát COD | G-02 cần so tiền dự kiến, đã thu và thực nhận. P6 dùng Reconciliation qua Statements API trong BPMN-03. ADR-04 quy định dữ liệu tiền và hóa đơn tách riêng. | TC-05 kiểm tình huống COD thiếu nhưng có hóa đơn phí bằng đúng khoản thiếu. |
| FR-09 — Ghi chênh lệch COD | G-02/G-05 cần hồ sơ chênh lệch có thể truy lại. P6 dùng Case Management qua Cases API trong BPMN-03, theo ADR-04. | TC-05 kiểm mở hồ sơ thiếu 20.000 đồng COD. |
| FR-10 — Lưu lịch sử đơn, tồn và tiền | G-05 áp dụng cho P1 đến P6. Audit và ledger lưu dấu vết qua API và sự kiện. ADR-02/03/04 quy định lịch sử tồn, thông báo và tiền. | TC-02 kiểm ghi nhận callback lặp, TC-06 kiểm biến động hoàn, TC-09 kiểm giữ sự kiện cũ. |
| FR-11 — Báo cáo | G-02/G-03 cần theo dõi tiền còn phải thu và hàng hoàn. P6 dùng Reporting qua Dashboard API. ADR-04 định nghĩa dữ liệu phục vụ đối soát và báo cáo. | `Report fixture` cung cấp dữ liệu mẫu để đối chiếu số tổng với chi tiết. File chưa nêu một TC riêng cho báo cáo. |
| FR-12 — Phân quyền vai trò | G-05 cần kiểm soát và truy lại hành động. Các vai trò nghiệp vụ sử dụng Backoffice (giao diện vận hành) qua API đăng nhập và quản trị. Bảng nối đến ADR-01/03. | TC-07 kiểm một trường hợp CSKH bị từ chối khi điều chỉnh. |
| REQ-COD-01 — Giao thất bại và chuyển hoàn | G-03 dùng P4/P5 với Shipping và Return trong BPMN-02. ADR-02/03 liên quan cập nhật kho và giao tiếp đối tác. | TC-06 kiểm nhận hoàn và QC đạt, TC-09 kiểm xử lý trạng thái vận chuyển đến muộn. |
| REQ-COD-02 — Đối soát ba chiều | G-02 dùng P6 và Reconciliation trong BPMN-03. ADR-04 quy định ba mốc tiền và kiểm hóa đơn riêng. | TC-05 kiểm ba mốc tiền và mở hồ sơ thiếu chuyển COD. |
| REQ-COD-03 — Tồn hàng hoàn chính xác | G-04 dùng P5, Return và Inventory trong BPMN-02. ADR-02 quy định ghi tồn sau khi thực nhận và kiểm đạt. | TC-06 kiểm chống nhập lặp và thời điểm RESTOCK. |
| EXT-01 — QR theo đơn | G-01/G-02 dùng P3, Payment và QR Payment Adapter. BPMN-01 mô tả nhận callback. ADR-03/04 quy định tích hợp và ghi số tiền. | TC-01 kiểm luồng thành công, TC-02 kiểm gửi lặp, TC-10 kiểm xác nhận sát hạn. |
| EXT-02 — Đổi trả sau giao và hoàn tiền | G-03/G-04 dùng P5, Return và Payment trong BPMN-02 và refund API (giao diện hoàn tiền). ADR-02/04 liên quan tồn và bút toán. | TC-06 kiểm tiếp nhận và QC. Phê duyệt, gửi yêu cầu hoàn và ghi giao dịch hoàn tiền chưa có test riêng trong bảng. |
| EXT-03 — Đối soát QR | G-02 dùng P6 và Reconciliation trong BPMN-03 theo ADR-04. So sổ thanh toán với bảng kê đơn vị QR và tiền ngân hàng. | `QR reconciliation fixture` là bộ dữ liệu mẫu để kiểm các trường hợp khớp và lệch. Bảng chưa ghi mã TC riêng. |
| NFR-01 — Hiệu năng | G-01 cần Order query API đáp ứng tải. Bảng nối đến góc nhìn công nghệ/ứng dụng và ADR-01. | QA-01 nêu số người dùng giả lập, dữ liệu, ngưỡng thời gian và tỷ lệ lỗi. Cần báo cáo chạy tải để kết luận. |
| NFR-02 — Tính sẵn sàng | G-01 nối tới dịch vụ hạ tầng, health check và backup theo ADR-01. | TC-08 kiểm phục hồi dữ liệu. Mục tiêu sẵn sàng 99,5% theo tháng cần chỉ số giám sát vận hành theo tháng. |
| NFR-03/04 — Chống trùng và phục hồi tích hợp | G-04/G-05 dùng Inbox, ledger và Outbox qua webhook và worker thử lại. ADR-02/03 quy định tính nhất quán và gửi nhận. | TC-02 kiểm thanh toán lặp, TC-03 kiểm giữ hàng đồng thời, TC-04 kiểm retry, TC-06 kiểm nhận hoàn lặp. |
| NFR-05 — Bảo mật | G-05 nối TLS, RBAC và logging với các điểm xác thực và webhook. ADR-03 nêu xác thực thông báo đến. | TC-07 kiểm phân quyền ở API điều chỉnh. TLS, xác thực webhook và quản lý bí mật cần bằng chứng tương ứng. |
| NFR-06/08 — Truy vết và toàn vẹn tài chính | G-02/G-04/G-05 dùng ledger và audit trong điều chỉnh và đối soát. ADR-02/04 quy định cách ghi tồn và tiền. | TC-05 kiểm hồ sơ lệch tiền, TC-06 kiểm biến động hàng hoàn, TC-08 kiểm tính đầy đủ của dữ liệu phục hồi. |
| NFR-07 — Khả năng bảo trì | G-01 cần phân rõ quyền sở hữu dữ liệu. Module contracts là giao diện trao đổi giữa các phân hệ, theo ADR-01. | `Dependency test` kiểm quy tắc như phân hệ này không ghi trực tiếp bảng của phân hệ khác. Bảng chưa ghi mã TC riêng. |

## 5. Exit criteria — Điều kiện kết thúc phần kiểm chứng

1. **Các test ưu tiên phải đạt.** File yêu cầu TC-01 đến TC-07 pass (kết quả chạy khớp với phần Then). TC-08 cần biên bản phục hồi hoặc được ghi nhận là rủi ro còn lại. TC-09 và TC-10 vẫn là các test được mô tả trong kế hoạch và có liên hệ truy vết.
2. **Mỗi FR/NFR có vị trí và bằng chứng.** Mở ma trận để tìm phần tử thiết kế thực hiện yêu cầu và biết bài kiểm thử nào kiểm nó. Khi một test chỉ phủ một trường hợp, kết luận đạt cần giới hạn trong phần đã kiểm.
3. **Tên trạng thái thống nhất.** Tài liệu, API, UI (giao diện người dùng) và DB cùng dùng tên chuẩn, ví dụ `RETURNED` cho trạng thái vận đơn tương ứng. Tên hiển thị đã dịch có thể dùng chú thích tiếng Việt để người đọc hiểu.
4. **Lệch tiền hoặc tồn phải có dấu vết xử lý.** Khoản COD thiếu có hồ sơ chênh lệch. Một lần sửa số tồn có dòng điều chỉnh và nhật ký cho biết ai làm, khi nào, vì sao và dựa vào chứng từ nào.

Xem thêm [từ điển thuật ngữ chung của dự án](../07_tu_dien_thuat_ngu.md) để tra các thuật ngữ xuất hiện ngoài file 05.
