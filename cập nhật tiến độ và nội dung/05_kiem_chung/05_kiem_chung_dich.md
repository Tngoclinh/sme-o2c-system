# Kiểm chứng kiến trúc

Đọc [bản giải thích từng bảng và từng dòng](giai_thich_05_kiem_chung.md) để tra thuật ngữ, ký hiệu và ví dụ của từng mục.

## Cách đọc tài liệu kiểm chứng

Thiết kế kiến trúc không chỉ cần “trông hợp lý” mà phải chỉ ra cách chứng minh. Tài liệu này có bốn phần:

1. **Danh sách rủi ro (Risk register) — danh sách rủi ro:** điều gì có thể sai, mức nguy hiểm và cách giảm rủi ro.
2. **Kịch bản kiểm tra chất lượng (Quality scenario) — tình huống kiểm tra chất lượng:** đặt hệ thống vào một tình huống cụ thể và đo phản ứng.
3. **Trường hợp kiểm thử (Test case) — trường hợp kiểm thử:** dữ liệu ban đầu, hành động và kết quả mong đợi.
4. **Truy vết (Traceability) — truy vết:** nối một yêu cầu đến mô hình, quyết định và bài kiểm thử để tránh viết yêu cầu nhưng không triển khai hoặc không kiểm tra.

Ví dụ: yêu cầu “không ghi tiền hai lần” được nối đến thiết kế hộp thư nhận (Inbox), ADR-03 và bài kiểm thử gửi cùng thông báo tự động (webhook) 10 lần.

## 1. Danh sách rủi ro (Risk register)

Thang điểm Probability (P) và Impact (I): 1–5; Score = P×I. Residual là điểm kỳ vọng sau kiểm soát.

- `P` là khả năng xảy ra: 1 là rất hiếm, 5 là rất thường xuyên.
- `I` là mức ảnh hưởng: 1 là nhỏ, 5 là rất nghiêm trọng.
- `Score` càng cao thì càng cần ưu tiên xử lý.
- `Prevent` là ngăn ngừa; `Detect` là phát hiện; `Recover` là khôi phục.
- `Residual` là điểm rủi ro còn lại sau khi đã áp dụng biện pháp.

| ID   | Rủi ro / tác nhân kích hoạt (trigger)                           |   P |   I | Điểm | Ngăn ngừa / Phát hiện / Khôi phục                                                                                                          | Phụ trách  | Rủi ro còn lại |
| ---- | --------------------------------------------------------------- | --: | --: | ---: | ------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | -------------: |
| R-01 | Hai đơn giữ cùng tồn cuối                                       |   4 |   5 |   20 | Giữ chỗ trọn gói, khóa duy nhất, kiểm thử đồng thời; nhả hàng khi quá hạn                                                                  | Kho        |              6 |
| R-02 | Thông báo tự động (webhook) về thanh toán/vận đơn bị lặp        |   5 |   5 |   25 | Khóa duy nhất ở hộp thư nhận, bộ xử lý lặp an toàn, kiểm toán; chạy lại an toàn                                                            | Tích hợp   |              5 |
| R-03 | Thông báo tự động giả mạo/bị sửa dữ liệu                        |   3 |   5 |   15 | Mã hóa TLS, chữ ký/mã xác thực, dấu thời gian/khung giờ chống gửi lại, giới hạn tần suất, đổi khóa bí mật định kỳ                          | Bảo mật/IT |              6 |
| R-04 | Thông báo gọi về (Callback) mất hoặc sai thứ tự                 |   4 |   4 |   16 | Hộp thư gửi/nhận, kiểm soát chuyển trạng thái, chủ động hỏi lại để đối soát, hàng chờ xử lý tay                                            | Tích hợp   |              8 |
| R-05 | Hàng RTO/return nhập kho hai lần hoặc chưa QC đã bán            |   4 |   5 |   20 | Chống quét trùng mã vận đơn/RMA, trạng thái QC, biến động tồn (StockEntry) chỉ ghi thêm, cách ly                                           | Kho        |              6 |
| R-06 | Thiếu tiền COD chuyển về, bù trừ nhầm phí hoặc hóa đơn ĐVVC sai |   4 |   5 |   20 | Đối soát tổng COD ba chiều; hóa đơn vận chuyển kiểm riêng theo vận đơn/biểu phí; hồ sơ lệch + theo dõi thời gian tồn đọng                  | Kế toán    |              8 |
| R-07 | Lộ thông tin cá nhân (PII)/dùng API quản trị vượt quyền         |   3 |   5 |   15 | Phân quyền theo vai trò (RBAC), kiểm thử vượt quyền (BOLA/BFLA), che dữ liệu trong nhật ký, lấy tối thiểu dữ liệu, kiểm toán truy cập      | IT         |              6 |
| R-08 | Lỗi cơ sở dữ liệu/máy ảo làm mất dữ liệu                        |   2 |   5 |   10 | Sao lưu hằng ngày, diễn tập khôi phục, kiểm tra tình trạng hệ thống, nhật ký giao dịch, mục tiêu mất dữ liệu/thời gian khôi phục (RPO/RTO) | IT         |              6 |

Rủi ro còn lại (Residual risk) R-04/R-06 cần nhà tài trợ (sponsor) chấp nhận ở bản chạy thử (prototype) vì không tích hợp ĐVVC/Đơn vị QR/ngân hàng thật.

## 2. Tình huống kiểm tra chất lượng (Quality attribute scenarios)

Mỗi dòng mô tả: ai/cái gì tạo ra tác động → hệ thống đang ở điều kiện nào → hệ thống phải phản ứng thế nào → đo bằng con số gì. `p95 < 2 giây` nghĩa là ít nhất 95 trong 100 lần gọi API phải trả lời dưới 2 giây, không phải mọi lần đều dưới 2 giây.

| ID    | Nguồn/Tác động                                                              | Điều kiện                      | Phản ứng                                                                          | Chỉ số đo                                                          | Bằng chứng        |
| ----- | --------------------------------------------------------------------------- | ------------------------------ | --------------------------------------------------------------------------------- | ------------------------------------------------------------------ | ----------------- |
| QA-01 | 50 người dùng tra cứu đơn                                                   | Tải bình thường, 10 nghìn đơn  | API trả đúng quyền                                                                | 95% yêu cầu (p95) dưới 2 giây, lỗi dưới 1%                         | Báo cáo k6/JMeter |
| QA-02 | Đơn vị QR gửi cùng thông báo gọi về (callback) 10 lần                       | Vận hành bình thường           | Một bút toán thanh toán; 10 bản ghi nhận hoặc 1 bản ghi nhận + số lần trùng       | Số bút toán có hiệu lực = 1                                        | TC-02             |
| QA-03 | 20 yêu cầu giữ mã hàng (SKU) còn 5                                          | Đồng thời                      | 5 thành công, 15 hết hàng                                                         | Tồn khả dụng ≥0, không giữ chỗ trùng                               | TC-03             |
| QA-04 | API đơn vị vận chuyển lỗi 5xx 3 lần                                         | Đối tác ngừng hoạt động        | Hộp thư gửi thử lại, không mất yêu cầu; sau đó thành công                         | 1 vận đơn phía đối tác, số lần thử lại = 3                         | TC-04             |
| QA-05 | ĐVVC thu COD 500k nhưng chỉ chuyển 480k, đồng thời có hóa đơn phí 20k riêng | Khi chạy đối soát              | Không được bù trừ; mở hồ sơ thiếu tiền chuyển về 20k, hóa đơn xử lý ở luồng riêng | Hồ sơ có người phụ trách, số tiền, mã tham chiếu nguồn             | TC-05             |
| QA-06 | Kho quét cùng kiện chuyển hoàn (RTO) hai lần                                | Khi nhận hàng hoàn             | Lần hai báo trùng, không thay đổi gì                                              | 1 bút toán nhận/QC                                                 | TC-06             |
| QA-07 | CSKH gọi điểm API điều chỉnh                                                | Đã đăng nhập nhưng sai vai trò | Từ chối và ghi nhật ký kiểm toán                                                  | HTTP 403, sổ không đổi                                             | TC-07             |
| QA-08 | Khôi phục bản sao lưu gần nhất                                              | Diễn tập khôi phục             | Ứng dụng đọc được đơn/sổ                                                          | Mất dữ liệu tối đa (RPO) ≤24 giờ, thời gian khôi phục (RTO) ≤4 giờ | TC-08             |

## 3. Các trường hợp kiểm thử (Test cases)

`Given–When–Then` có thể đọc là **Cho trước–Khi–Thì**. Ví dụ: cho trước kho còn 5 sản phẩm; khi 20 người cùng đặt mỗi người 1 sản phẩm; thì chỉ 5 người thành công và số tồn không âm.

| TC                                                       | Cho trước                                                                                                                             | Khi thực hiện                                         | Kết quả cần có                                                                                                                                       |
| -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| TC-01 luồng QR thuận lợi (Happy QR)                      | Tồn khả dụng của mã hàng = 10; hàng 280k + phí giao khách trả 20k                                                                     | Tạo yêu cầu QR 300k, nhận thông báo hợp lệ, giao hàng | Thanh toán `PAID` 300k, phí QR = 0; COD của vận đơn = 0; chốt giữ chỗ; các mã truy về cùng đơn                                                       |
| TC-02 Thanh toán gửi lặp (Duplicate payment)             | Thanh toán đang chờ (`PENDING`)                                                                                                       | Gửi cùng `external_event_id` 10 lần                   | 01 bút toán `PAID`; lần sau trả 200, không đổi dữ liệu; ghi nhật ký trùng                                                                            |
| TC-03 Bán vượt tồn (Oversell)                            | Tồn khả dụng = 5                                                                                                                      | 20 yêu cầu song song, mỗi yêu cầu số lượng 1          | Đúng 5 thành công; 15 xung đột; quy tắc số dư vẫn đúng                                                                                               |
| TC-04 Khôi phục hộp thư gửi (Outbox recovery)            | Đơn vị vận chuyển giả lập lỗi 3 lần                                                                                                   | Tiến trình nền thử lại                                | Lần 4 tạo đúng 01 vận đơn; không trùng đơn phía đối tác                                                                                              |
| TC-05 Tổng tiền COD (COD gross) và hóa đơn riêng         | Nhân viên giao hàng (Shipper) thu hộ 500k đúng theo đơn. Bảng kê ĐVVC ghi 500k, sao kê tài khoản shop ghi 480k, hóa đơn phí riêng 20k | Chạy đối soát                                         | Mở hồ sơ `MISSING_REMITTANCE_20K`; không lấy hóa đơn bù vào COD; hóa đơn được kiểm/thanh toán riêng                                                  |
| TC-06 Quét trùng hàng chuyển hoàn (RTO duplicate)        | Vận đơn đã chuyển hoàn (`RETURNED`)                                                                                                   | Quét cùng mã vận đơn hai lần                          | Một `RETURN_TO_QC`; sau khi QC đạt, một `RESTOCK`                                                                                                    |
| TC-07 Phân quyền (Authorization)                         | Người dùng vai trò CSKH (`CS`)                                                                                                        | Gọi `POST adjustment`                                 | 403; nhật ký bảo mật ghi người dùng/hành động                                                                                                        |
| TC-08 Khôi phục bản sao lưu (Backup restore)             | Có bản sao lưu chạy thử                                                                                                               | Khôi phục vào cơ sở dữ liệu sạch                      | Số lượng/mã kiểm tra của `Order`, `StockEntry`, `PaymentEntry` khớp                                                                                  |
| TC-09 Sự kiện vận đơn sai thứ tự (Out-of-order shipment) | Vận đơn đang vận chuyển (`IN_TRANSIT`)                                                                                                | `DELIVERED` đến trước, sự kiện cũ `PICKED_UP` đến sau | Giữ `DELIVERED`; lưu sự kiện cũ, không lùi trạng thái                                                                                                |
| TC-10 Hết hạn QR trùng lúc thanh toán (QR timeout race)  | Hết giờ và thông báo thanh toán đến gần như cùng lúc                                                                                  | Hai bộ xử lý cùng chạy                                | Khóa cơ sở dữ liệu chỉ cho một kết quả; nếu thanh toán thắng thì không nhả hàng; nếu hết hạn thắng thì thông báo vào hồ sơ lệch/chính sách hoàn tiền |

## 4. Ma trận truy vết (Traceability matrix)

Mỗi hàng bắt đầu từ một yêu cầu. Các cột sau trả lời yêu cầu đó phục vụ mục tiêu nào, nằm ở quy trình/phần mềm nào, chịu quyết định kiến trúc nào và được chứng minh bởi bài kiểm thử nào. Một yêu cầu không có bài kiểm thử là yêu cầu chưa có bằng chứng hoàn thành.

| Yêu cầu    | Mục tiêu       | ArchiMate Business/Application                                               | BPMN/API                                                              | ADR          | Kiểm thử                               |
| ---------- | -------------- | ---------------------------------------------------------------------------- | --------------------------------------------------------------------- | ------------ | -------------------------------------- |
| FR-01      | G-01,G-05      | P1 / Order Management                                                        | BPMN-01; Orders API                                                   | ADR-01       | TC-01                                  |
| FR-02      | G-04           | P2 / Inventory dịch vụ (Service)                                             | BPMN-01; giữ chỗ (Reservations) API                                   | ADR-02       | TC-03, TC-10                           |
| FR-03      | G-01           | P1/P3 / Order+Payment                                                        | BPMN-01; bước thanh toán (checkout) API                               | ADR-01       | TC-01                                  |
| FR-04      | G-01,G-06      | P2/P4 / vận chuyển (Shipping)+bộ kết nối đơn vị vận chuyển (Carrier Adapter) | BPMN-01; vận đơn (Shipments) API                                      | ADR-03       | TC-04                                  |
| FR-05      | G-03,G-05      | P4 / bộ kết nối đơn vị vận chuyển (Carrier Adapter)                          | BPMN-01/02; đơn vị vận chuyển (Carrier) thông báo tự động (Webhook)   | ADR-03       | TC-04, TC-09                           |
| FR-06      | G-03           | P4/P5 / vận chuyển (Shipping)+trả hàng (Return)                              | BPMN-02                                                               | ADR-03       | TC-06, TC-09                           |
| FR-07      | G-03,G-04      | P5 / trả hàng (Return)+Inventory                                             | BPMN-02; Returns/QC API                                               | ADR-02       | TC-06                                  |
| FR-08      | G-02           | P6 / đối soát (Reconciliation)                                               | BPMN-03; bảng kê (Statements) API                                     | ADR-04       | TC-05                                  |
| FR-09      | G-02,G-05      | P6 / quản lý hồ sơ lệch (Case Management)                                    | BPMN-03; hồ sơ (Cases) API                                            | ADR-04       | TC-05                                  |
| FR-10      | G-05           | P1–P6 / kiểm toán (audit)+sổ biến động (ledger)                              | Tất cả API/event                                                      | ADR-02,03,04 | TC-02, TC-06, TC-09                    |
| FR-11      | G-02,G-03      | P6 / Reporting                                                               | Bảng tổng quan (Dashboard) API                                        | ADR-04       | report fixture                         |
| FR-12      | G-05           | Vai trò nghiệp vụ (Business roles) / trang quản trị (Backoffice)             | Auth & admin API                                                      | ADR-01,03    | TC-07                                  |
| REQ-COD-01 | G-03           | P4/P5 / vận chuyển (Shipping)+trả hàng (Return)                              | BPMN-02                                                               | ADR-02,03    | TC-06, TC-09                           |
| REQ-COD-02 | G-02           | P6 / đối soát (Reconciliation)                                               | BPMN-03                                                               | ADR-04       | TC-05                                  |
| REQ-COD-03 | G-04           | P5 / trả hàng (Return)+Inventory                                             | BPMN-02                                                               | ADR-02       | TC-06                                  |
| EXT-01     | G-01,G-02      | P3 / Payment+bộ kết nối thanh toán QR (QR Payment Adapter)                   | BPMN-01; QR thông báo gọi về (callback)                               | ADR-03,04    | TC-01, TC-02, TC-10                    |
| EXT-02     | G-03,G-04      | P5 / trả hàng (Return)+Payment                                               | BPMN-02; hoàn tiền (refund) API                                       | ADR-02,04    | TC-06                                  |
| EXT-03     | G-02           | P6 / đối soát (Reconciliation)                                               | BPMN-03                                                               | ADR-04       | QR đối soát (reconciliation) fixture   |
| NFR-01     | G-01           | Technology/application góc nhìn (view)                                       | Order query API                                                       | ADR-01       | QA-01                                  |
| NFR-02     | G-01           | Dịch vụ công nghệ (Technology services)                                      | Health/backup                                                         | ADR-01       | TC-08                                  |
| NFR-03/04  | G-04,G-05      | Inbox/ledger/outbox                                                          | Thông báo tự động (Webhooks), thử lại (retry) tiến trình nền (worker) | ADR-02,03    | TC-02, TC-03, TC-04, TC-06             |
| NFR-05     | G-05           | TLS/RBAC/logging                                                             | Auth & thông báo tự động (webhook) điểm truy cập (endpoints)          | ADR-03       | TC-07                                  |
| NFR-06/08  | G-02,G-04,G-05 | Ledger/audit                                                                 | Adjustment/reconciliation                                             | ADR-02,04    | TC-05, TC-06, TC-08                    |
| NFR-07     | G-01           | Application quyền sở hữu (ownership)                                         | Phân hệ (Module) thỏa thuận (contracts)                               | ADR-01       | Phụ thuộc (dependency) kiểm thử (test) |

### Truy vết tối thiểu 03 yêu cầu xuyên các mô hình

Traceability matrix giống như một sợi dây nối từ "mục đích làm cái này để làm gì" → "nằm ở phần nào của hệ thống" → "quyết định kỹ thuật nào chi phối" → "làm sao chứng minh nó chạy đúng".

**Ba chuỗi truy vết xuyên mô hình từ yêu cầu đến bằng chứng kiểm thử:**

| Chuỗi | Yêu cầu    | Mục tiêu   | ArchiMate (Business/Application)  | BPMN/API             | ADR            | Kiểm thử            |
| :---: | ---------- | ---------- | --------------------------------- | -------------------- | -------------- | ------------------- |
|   1   | FR-01      | G-01, G-05 | P1 / Order Management             | BPMN-01; Orders API  | ADR-01         | TC-01               |
|   2   | EXT-01     | G-01, G-02 | P3 / Payment + QR Payment Adapter | BPMN-01; QR callback | ADR-03, ADR-04 | TC-01, TC-02, TC-10 |
|   3   | REQ-COD-01 | G-03       | P4/P5 / Shipping + Return         | BPMN-02              | ADR-02, ADR-03 | TC-06, TC-09        |

**Nhận xét:** Ba chuỗi trên đều đi đủ năm lớp: yêu cầu, mục tiêu, mô hình ArchiMate, BPMN/API, quyết định kiến trúc và bài kiểm thử. Vì vậy mỗi yêu cầu đều có bằng chứng hoàn thành. Các chuỗi có điểm giao nhau rõ ràng:

- Chuỗi 1 và chuỗi 2 cùng nằm trên `BPMN-01` và cùng được `TC-01` kiểm chứng. Luồng đặt hàng và luồng thanh toán QR vì thế được chứng minh trong cùng một kịch bản.
- Chuỗi 2 và chuỗi 3 cùng chịu `ADR-03`, tức quyết định kiến trúc về tích hợp bên ngoài (adapter, webhook, inbox/outbox). Quyết định này chi phối cả thanh toán QR lẫn vận chuyển và hoàn hàng.
- Chuỗi 2 (`TC-02`) và chuỗi 3 (`TC-06`) cùng nằm trong nhóm kiểm thử của `FR-10` (audit và ledger). Điều này cho thấy các luồng nghiệp vụ khác nhau đều đổ về một cơ chế ghi vết chung.

## 5. Điều kiện hoàn thành (Exit criteria)

`Exit criteria` là điều kiện để nhóm được phép kết luận phần thiết kế/prototype đã hoàn thành. Nếu bài kiểm thử quan trọng chưa đạt hoặc số tiền/tồn kho chưa giải thích được, nhóm không nên đánh dấu hoàn thành.

- Tất cả kiểm thử (test) critical TC-01…TC-07 pass; TC-08 có biên bản khôi phục (restore) hoặc được ghi rõ là rủi ro còn lại (residual risk).
- Không có FR/NFR không ánh xạ đến ít nhất một model phần tử (element) và bằng chứng (proof).
- Trạng thái (State) names trong tài liệu, API, UI và database giống nhau.
- Mọi không khớp (mismatch) tài chính/tồn kho đều thành hồ sơ (case) hoặc sổ biến động (ledger) bút toán (entry); không “sửa tay” không kiểm toán (audit).
