# BPMN-03 – Đối soát COD/QR và hóa đơn vận chuyển

## Đầu ra cần tạo

Tạo tệp draw.io chỉnh sửa được. Trả XML hoàn chỉnh có gốc `mxfile` để lưu dưới đuôi `.drawio`. Dùng ký hiệu BPMN, nhãn tiếng Việt, nền trắng và viền tối. Bố trí luồng chính từ trái sang phải. Dùng các mã trong bảng để định danh và nối đúng phần tử, lấy nhãn hiển thị từ cột tương ứng.

Dùng mũi tên liền cho thứ tự công việc trong Shop SME, đường đứt có vòng tròn rỗng ở nguồn và mũi tên rỗng ở đích cho thông điệp giữa các khung tổ chức (pool), đường chấm cho liên kết dữ liệu. Vẽ cổng XOR hình thoi có dấu X, cổng dựa trên sự kiện nối trực tiếp tới sự kiện chờ, sự kiện thông điệp có phong bì, sự kiện thời gian có đồng hồ và sự kiện kết thúc có viền dày. Đánh dấu nhánh mặc định theo bảng.

Xếp ba điểm bắt đầu bên trái. Bố trí nhánh hóa đơn phí riêng với vùng kiểm tiền thực nhận và vòng xác minh chênh lệch.

## Logic nghiệp vụ theo trình tự

1. ĐVVC gửi bảng kê COD hoặc hóa đơn phí. Đơn vị QR gửi bảng kê QR. Mỗi hồ sơ khởi động một phiên quy trình theo thông điệp tương ứng. Shop kiểm tra hồ sơ rồi phân luồng nếu hợp lệ. Hồ sơ lỗi được yêu cầu bổ sung.
2. COD theo kỳ tháng. Ghép số dự kiến thu theo đơn hoặc vận đơn đủ điều kiện với số ĐVVC báo đã thu. Loại đơn đã xác nhận UNCOLLECTED khỏi số phải chuyển. Khi bảng kê khớp, xác nhận một lần theo mã kỳ. Sau đó ĐVVC chuyển đủ tiền đã thu, shop kiểm số thực vào tài khoản.
3. QR dùng ba nguồn gồm PaymentEntry, bảng kê đơn vị QR và tiền vào tài khoản. Dùng chứng từ và mã giao dịch để xử lý các khoản hoàn. Giả định phí xử lý QR bằng 0.
4. Nếu chưa có chứng từ ngân hàng và chưa đến hạn, chờ sao kê hoặc mốc đến hạn. Nhận sao kê thì lưu mã tham chiếu rồi tra lại. Đến hạn thì kiểm tra lại. Nếu vẫn thiếu chứng từ hoặc số liệu lệch, mở hồ sơ chênh lệch. Chỉ ghi thực nhận và chốt khi ba nguồn khớp.
5. Hóa đơn vận chuyển được kiểm theo vận đơn, biểu phí và phụ phí. Nếu đúng, duyệt và ghi giao dịch shop trả phí riêng. Ví dụ ĐVVC báo thu 300.000 đồng, shop thực nhận 280.000 đồng và có hóa đơn phí 20.000 đồng thì hồ sơ COD vẫn ghi thiếu 20.000 đồng.
6. Kế toán lưu và xác minh chênh lệch. Có đủ bằng chứng để xử lý lại thì lưu chứng từ và quay về bước phân loại hồ sơ. Chưa đủ thì để hồ sơ mở. Ghép theo mã vận đơn, mã giao dịch hoặc mã chuyển khoản theo kỳ. Sai số cho phép trong bản chạy thử (prototype) bằng 0 đồng.

## Khung tổ chức (Pool) và làn công việc

| Mã khung tổ chức (pool) | Tên hiển thị                  | Cách vẽ                                                                    |
| ----------------------- | ----------------------------- | -------------------------------------------------------------------------- |
| `B3_shop`               | Shop SME                      | Khung tổ chức (Pool) có các làn bên dưới                                   |
| `B3_carrier`            | Đơn vị vận chuyển             | Khung tổ chức (Pool) bên ngoài dạng hộp đen, thông điệp nối vào đường biên |
| `B3_qr`                 | Đơn vị cung cấp thanh toán QR | Khung tổ chức (Pool) bên ngoài dạng hộp đen, thông điệp nối vào đường biên |
| `B3_bank`               | Ngân hàng nhận tiền của shop  | Khung tổ chức (Pool) bên ngoài dạng hộp đen, thông điệp nối vào đường biên |

| Mã làn           | Tên làn trong Shop SME |
| ---------------- | ---------------------- |
| `B3_Lane_import` | Tiếp nhận hồ sơ        |
| `B3_Lane_match`  | Đối soát tự động       |
| `B3_Lane_acc`    | Kế toán                |

## Danh sách nút và thứ tự nối

Mỗi mục trong cột **Nối tiếp đến** là một mũi tên liền từ nút hiện tại tới nút đích. Giữ nhãn điều kiện, các điểm hợp nhánh và những đường quay lại theo đúng bảng.

| Mã nút            | Làn              | Loại phần tử BPMN                  | Nhãn trên sơ đồ                           | Nối tiếp đến                                                                      |
| ----------------- | ---------------- | ---------------------------------- | ----------------------------------------- | --------------------------------------------------------------------------------- |
| `B3_startCod`     | `B3_Lane_import` | Bắt đầu nhận thông điệp            | Đã nhận bảng kê COD                       | `B3_import`                                                                       |
| `B3_startQr`      | `B3_Lane_import` | Bắt đầu nhận thông điệp            | Đã nhận bảng kê QR                        | `B3_import`                                                                       |
| `B3_startInvoice` | `B3_Lane_import` | Bắt đầu nhận thông điệp            | Đã nhận hóa đơn vận chuyển                | `B3_import`                                                                       |
| `B3_import`       | `B3_Lane_import` | Tác vụ tự động                     | Nhập và kiểm tra hồ sơ                    | `B3_valid`                                                                        |
| `B3_valid`        | `B3_Lane_import` | Cổng XOR                           | Hồ sơ hợp lệ?                             | Có → `B3_type`<br>Không → mặc định → `B3_reject`                                  |
| `B3_reject`       | `B3_Lane_import` | Tác vụ người dùng                  | Ghi lỗi và yêu cầu bổ sung                | `B3_rejectEnd`                                                                    |
| `B3_rejectEnd`    | `B3_Lane_import` | Kết thúc                           | Đã trả hồ sơ lỗi                          | Kết thúc                                                                          |
| `B3_type`         | `B3_Lane_match`  | Cổng XOR                           | Loại hồ sơ?                               | Bảng kê COD → `B3_cod`<br>Bảng kê QR → `B3_qrCheck`<br>Hóa đơn phí → `B3_invoice` |
| `B3_cod`          | `B3_Lane_match`  | Tác vụ tự động                     | So COD theo đơn với bảng kê               | `B3_codOk`                                                                        |
| `B3_codOk`        | `B3_Lane_match`  | Cổng XOR                           | Bảng kê COD khớp?                         | Có → `B3_confirmed`<br>Không → mặc định → `B3_case`                               |
| `B3_confirm`      | `B3_Lane_match`  | Tác vụ gửi                         | Gửi xác nhận bảng kê COD                  | `B3_bankCheck`                                                                    |
| `B3_qrCheck`      | `B3_Lane_match`  | Tác vụ tự động                     | So giao dịch QR với bảng kê               | `B3_qrOk`                                                                         |
| `B3_qrOk`         | `B3_Lane_match`  | Cổng XOR                           | Bảng kê QR khớp?                          | Có → `B3_bankCheck`<br>Không → mặc định → `B3_case`                               |
| `B3_invoice`      | `B3_Lane_acc`    | Tác vụ người dùng                  | Kiểm hóa đơn phí theo vận đơn             | `B3_invoiceOk`                                                                    |
| `B3_invoiceOk`    | `B3_Lane_acc`    | Cổng XOR                           | Hóa đơn đúng?                             | Có → `B3_invoicePay`<br>Không → mặc định → `B3_case`                              |
| `B3_invoicePay`   | `B3_Lane_acc`    | Tác vụ người dùng                  | Duyệt và ghi thanh toán phí riêng         | `B3_invoiceEnd`                                                                   |
| `B3_invoiceEnd`   | `B3_Lane_acc`    | Kết thúc                           | Đã xử lý hóa đơn phí                      | Kết thúc                                                                          |
| `B3_bankCheck`    | `B3_Lane_match`  | Tác vụ tự động                     | Tra chứng từ và hạn tiền về               | `B3_bankOk`                                                                       |
| `B3_bankOk`       | `B3_Lane_match`  | Cổng XOR                           | Có chứng từ thực nhận?                    | Có → `B3_compare`<br>Chưa có → mặc định → `B3_pending`                            |
| `B3_pending`      | `B3_Lane_match`  | Cổng XOR                           | Đã đến hạn chuyển tiền?                   | Có → `B3_case`<br>Chưa đến hạn → mặc định → `B3_wait`                             |
| `B3_wait`         | `B3_Lane_import` | Cổng dựa trên sự kiện              | Chờ sao kê hoặc đến hạn                   | `B3_gotBank`<br>`B3_due`                                                          |
| `B3_gotBank`      | `B3_Lane_import` | Sự kiện trung gian nhận thông điệp | Đã nhận sao kê bổ sung                    | `B3_saveBank`                                                                     |
| `B3_due`          | `B3_Lane_import` | Sự kiện trung gian chờ thời gian   | Đã đến hạn đối soát                       | `B3_bankCheck`                                                                    |
| `B3_compare`      | `B3_Lane_match`  | Tác vụ tự động                     | Kiểm ba nguồn tiền                        | `B3_matched`                                                                      |
| `B3_matched`      | `B3_Lane_match`  | Cổng XOR                           | Ba nguồn khớp?                            | Có → `B3_post`<br>Không → mặc định → `B3_case`                                    |
| `B3_post`         | `B3_Lane_match`  | Tác vụ tự động                     | Ghi thực nhận và chốt đối soát            | `B3_ok`                                                                           |
| `B3_ok`           | `B3_Lane_match`  | Kết thúc                           | Đã chốt đối soát                          | Kết thúc                                                                          |
| `B3_case`         | `B3_Lane_acc`    | Tác vụ người dùng                  | Mở hoặc cập nhật hồ sơ chênh lệch         | `B3_investigate`                                                                  |
| `B3_investigate`  | `B3_Lane_acc`    | Tác vụ người dùng                  | Xác minh với chứng từ và đối tác          | `B3_updated`                                                                      |
| `B3_updated`      | `B3_Lane_acc`    | Cổng XOR                           | Đủ chứng từ xử lý lại?                    | Có → `B3_record`<br>Chưa đủ → mặc định → `B3_open`                                |
| `B3_record`       | `B3_Lane_acc`    | Tác vụ tự động                     | Lưu chứng từ đã xác minh                  | `B3_type`                                                                         |
| `B3_open`         | `B3_Lane_acc`    | Kết thúc                           | Còn hồ sơ chênh lệch mở                   | Kết thúc                                                                          |
| `B3_saveBank`     | `B3_Lane_import` | Tác vụ tự động                     | Lưu thông tin tiền vào theo mã tham chiếu | `B3_bankCheck`                                                                    |
| `B3_confirmed`    | `B3_Lane_match`  | Cổng XOR                           | Đã gửi xác nhận cho kỳ này?               | Đã gửi → `B3_bankCheck`<br>Chưa gửi → mặc định → `B3_confirm`                     |

## Thông điệp giữa các khung tổ chức (pool)

| Gửi từ       | Nhận tại          | Nhãn thông điệp                |
| ------------ | ----------------- | ------------------------------ |
| `B3_carrier` | `B3_startCod`     | Bảng kê COD theo kỳ            |
| `B3_qr`      | `B3_startQr`      | Bảng kê giao dịch QR           |
| `B3_carrier` | `B3_startInvoice` | Hóa đơn dịch vụ vận chuyển     |
| `B3_confirm` | `B3_carrier`      | Xác nhận bảng kê COD theo kỳ   |
| `B3_bank`    | `B3_gotBank`      | Sao kê hoặc thông báo tiền vào |

## Đối tượng dữ liệu và liên kết

| Mã đối tượng                 | Nhãn hiển thị                   |
| ---------------------------- | ------------------------------- |
| `B3_Data_Statement`          | Statement/Remittance và sao kê  |
| `B3_Data_CarrierInvoice`     | CarrierInvoice (hóa đơn phí)    |
| `B3_Data_ReconciliationCase` | ReconciliationCase (khoản lệch) |
| `B3_Data_PaymentEntry`       | PaymentEntry (tiền thực nhận)   |

| Từ                       | Đến                          | Ý nghĩa |
| ------------------------ | ---------------------------- | ------- |
| `B3_Data_CarrierInvoice` | `B3_invoice`                 | Đọc     |
| `B3_Data_Statement`      | `B3_compare`                 | Đọc     |
| `B3_post`                | `B3_Data_PaymentEntry`       | Ghi     |
| `B3_case`                | `B3_Data_ReconciliationCase` | Ghi     |

[Tài liệu chính BPMN](03_bpmn.md) · [Tệp nguồn BPMN 2.0](../../diagrams/bpmn_03_reconciliation.bpmn)
