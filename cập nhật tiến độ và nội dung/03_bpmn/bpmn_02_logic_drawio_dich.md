# BPMN-02 – Giao thất bại, chuyển hoàn và đổi/trả sau giao

## Đầu ra cần tạo

Tạo tệp draw.io chỉnh sửa được. Trả XML hoàn chỉnh có gốc `mxfile` để lưu dưới đuôi `.drawio`. Dùng ký hiệu BPMN, nhãn tiếng Việt, nền trắng và viền tối. Bố trí luồng chính từ trái sang phải. Dùng các mã trong bảng để định danh và nối đúng phần tử, lấy nhãn hiển thị từ cột tương ứng.

Dùng mũi tên liền cho thứ tự công việc trong Shop SME, đường đứt có vòng tròn rỗng ở nguồn và mũi tên rỗng ở đích cho thông điệp giữa các khung tổ chức (pool), đường chấm cho liên kết dữ liệu. Vẽ cổng XOR hình thoi có dấu X, cổng dựa trên sự kiện nối trực tiếp tới sự kiện chờ, sự kiện thông điệp có phong bì, sự kiện thời gian có đồng hồ và sự kiện kết thúc có viền dày. Đánh dấu nhánh mặc định theo bảng.

Đặt hai điểm bắt đầu thành hai hàng ở phía trái. Chừa một vùng cho đường quay lại sau khi giao lại thất bại và một vùng cho các hướng xử lý sau kiểm hàng.

## Logic nghiệp vụ theo trình tự

1. Luồng một bắt đầu khi ĐVVC báo giao thất bại hoặc khách từ chối nhận. Dùng mã sự kiện để tra lại ShipmentEvent nếu BPMN-01 đã ghi. Thông báo lặp chỉ có một hiệu lực.
2. Chỉ yêu cầu giao lại khi còn lượt và khách đồng ý. Bản chạy thử (Prototype) giả định tối đa hai lần giao. Nếu giao lại thành công, ghi kết quả và số COD đã thu nếu có. Nếu thất bại, quay lại bước ghi hoặc tra lần giao rồi đánh giá lại. Khi hết lượt hoặc khách không đồng ý, yêu cầu chuyển hoàn.
3. Luồng hai bắt đầu khi khách đã nhận hàng và yêu cầu đổi/trả. Kiểm tra điều kiện, với thời hạn chạy thử (demo) giả định là bảy ngày. Nếu hợp lệ, lập RMA và hướng dẫn khách. Nếu từ chối, ghi lý do và báo khách.
4. Hai đường xử lý hàng quay về gặp nhau tại bước thực nhận. Kho đối chiếu mã vận đơn hoặc RMA, ghi hàng vào khu chờ kiểm rồi kiểm chất lượng. Hàng đạt được nhập vào tồn bán được. Hàng không đạt được cách ly.
5. Chọn một hướng đã được duyệt. Chuyển hoàn COD chỉ ghi UNCOLLECTED khi xác nhận chưa thu. Đổi hàng thì giữ hàng thay thế và lập vận đơn. Hoàn QR phải chờ kết quả của đơn vị QR. Hoàn COD sau giao phải lưu chứng từ chi. Dòng hoàn tiền tham chiếu giao dịch gốc.
6. Nếu COD chuyển hoàn có số đã thu hoặc thông tin chưa rõ, hoặc yêu cầu hoàn QR thất bại, mở hồ sơ xác minh và để kế toán tiếp tục xử lý. Các hướng xử lý hoàn tất mới đi tới bước đóng hồ sơ.

## Khung tổ chức (Pool) và làn công việc

| Mã khung tổ chức (pool) | Tên hiển thị                  | Cách vẽ                                                                    |
| ----------------------- | ----------------------------- | -------------------------------------------------------------------------- |
| `B2_shop`               | Shop SME                      | Khung tổ chức (Pool) có các làn bên dưới                                   |
| `B2_buyer`              | Khách hàng                    | Khung tổ chức (Pool) bên ngoài dạng hộp đen, thông điệp nối vào đường biên |
| `B2_carrier`            | Đơn vị vận chuyển             | Khung tổ chức (Pool) bên ngoài dạng hộp đen, thông điệp nối vào đường biên |
| `B2_qr`                 | Đơn vị cung cấp thanh toán QR | Khung tổ chức (Pool) bên ngoài dạng hộp đen, thông điệp nối vào đường biên |

| Mã làn            | Tên làn trong Shop SME     |
| ----------------- | -------------------------- |
| `B2_Lane_ship`    | Điều phối và Bán hàng/CSKH |
| `B2_Lane_returns` | Xử lý hàng quay về         |
| `B2_Lane_stock`   | Kho                        |
| `B2_Lane_pay`     | Thanh toán và kế toán      |

## Danh sách nút và thứ tự nối

Mỗi mục trong cột **Nối tiếp đến** là một mũi tên liền từ nút hiện tại tới nút đích. Giữ nhãn điều kiện, các điểm hợp nhánh và những đường quay lại theo đúng bảng.

| Mã nút              | Làn               | Loại phần tử BPMN                  | Nhãn trên sơ đồ                  | Nối tiếp đến                                                                                                                                                                                                                          |
| ------------------- | ----------------- | ---------------------------------- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `B2_startFail`      | `B2_Lane_ship`    | Bắt đầu nhận thông điệp            | Đã nhận lần giao thất bại        | `B2_record`                                                                                                                                                                                                                           |
| `B2_record`         | `B2_Lane_ship`    | Tác vụ tự động                     | Ghi hoặc tra ShipmentEvent       | `B2_retryOk`                                                                                                                                                                                                                          |
| `B2_retryOk`        | `B2_Lane_ship`    | Cổng XOR                           | Còn lượt và khách đồng ý?        | Có → `B2_retry`<br>Không → mặc định → `B2_rto`                                                                                                                                                                                        |
| `B2_retry`          | `B2_Lane_ship`    | Tác vụ gửi                         | Yêu cầu giao lại                 | `B2_retryResult`                                                                                                                                                                                                                      |
| `B2_retryResult`    | `B2_Lane_ship`    | Sự kiện trung gian nhận thông điệp | Đã nhận kết quả giao lại         | `B2_retryDone`                                                                                                                                                                                                                        |
| `B2_retryDone`      | `B2_Lane_ship`    | Cổng XOR                           | Giao lại thành công?             | Không → mặc định → `B2_record`<br>Có → `B2_retrySuccess`                                                                                                                                                                              |
| `B2_retrySuccess`   | `B2_Lane_ship`    | Tác vụ tự động                     | Ghi đã giao và COD đã thu nếu có | `B2_retryEnd`                                                                                                                                                                                                                         |
| `B2_retryEnd`       | `B2_Lane_ship`    | Kết thúc                           | Giao lại thành công              | Kết thúc                                                                                                                                                                                                                              |
| `B2_rto`            | `B2_Lane_ship`    | Tác vụ gửi                         | Yêu cầu chuyển hoàn              | `B2_receive`                                                                                                                                                                                                                          |
| `B2_startReturn`    | `B2_Lane_returns` | Bắt đầu nhận thông điệp            | Đã nhận yêu cầu đổi/trả          | `B2_eligibility`                                                                                                                                                                                                                      |
| `B2_eligibility`    | `B2_Lane_returns` | Tác vụ người dùng                  | Kiểm tra điều kiện đổi/trả       | `B2_eligible`                                                                                                                                                                                                                         |
| `B2_eligible`       | `B2_Lane_returns` | Cổng XOR                           | Yêu cầu hợp lệ?                  | Có → `B2_rma`<br>Không → mặc định → `B2_reject`                                                                                                                                                                                       |
| `B2_reject`         | `B2_Lane_returns` | Tác vụ người dùng                  | Ghi lý do và báo khách           | `B2_rejectEnd`                                                                                                                                                                                                                        |
| `B2_rejectEnd`      | `B2_Lane_returns` | Kết thúc                           | Yêu cầu bị từ chối               | Kết thúc                                                                                                                                                                                                                              |
| `B2_rma`            | `B2_Lane_returns` | Tác vụ gửi                         | Lập RMA và gửi hướng dẫn         | `B2_receive`                                                                                                                                                                                                                          |
| `B2_receive`        | `B2_Lane_stock`   | Tác vụ thủ công                    | Thực nhận và đối chiếu mã kiện   | `B2_qc`                                                                                                                                                                                                                               |
| `B2_qc`             | `B2_Lane_stock`   | Tác vụ thủ công                    | Kiểm chất lượng hàng             | `B2_qcOk`                                                                                                                                                                                                                             |
| `B2_qcOk`           | `B2_Lane_stock`   | Cổng XOR                           | Bán lại được?                    | Có → `B2_restock`<br>Không → mặc định → `B2_quarantine`                                                                                                                                                                               |
| `B2_restock`        | `B2_Lane_stock`   | Tác vụ tự động                     | Ghi nhập lại hàng có thể bán     | `B2_decision`                                                                                                                                                                                                                         |
| `B2_quarantine`     | `B2_Lane_stock`   | Tác vụ tự động                     | Ghi đưa hàng vào khu cách ly     | `B2_decision`                                                                                                                                                                                                                         |
| `B2_decision`       | `B2_Lane_returns` | Tác vụ người dùng                  | Xác định hướng xử lý được duyệt  | `B2_action`                                                                                                                                                                                                                           |
| `B2_action`         | `B2_Lane_returns` | Cổng XOR                           | Hướng xử lý?                     | Chuyển hoàn COD đã xác nhận chưa thu → `B2_uncoll`<br>Đổi hàng được duyệt → `B2_replacement`<br>Hoàn QR được duyệt → `B2_sendRefund`<br>Trả sau giao COD đã thu, được duyệt → `B2_codRefund`<br>Cần xác minh → mặc định → `B2_verify` |
| `B2_uncoll`         | `B2_Lane_pay`     | Tác vụ tự động                     | Ghi COD chưa thu                 | `B2_close`                                                                                                                                                                                                                            |
| `B2_replacement`    | `B2_Lane_stock`   | Tác vụ tự động                     | Giữ hàng thay thế và lập vận đơn | `B2_close`                                                                                                                                                                                                                            |
| `B2_sendRefund`     | `B2_Lane_pay`     | Tác vụ gửi                         | Gửi yêu cầu hoàn QR              | `B2_refundResponse`                                                                                                                                                                                                                   |
| `B2_refundResponse` | `B2_Lane_pay`     | Sự kiện trung gian nhận thông điệp | Đã nhận kết quả hoàn QR          | `B2_refundOk`                                                                                                                                                                                                                         |
| `B2_refundOk`       | `B2_Lane_pay`     | Cổng XOR                           | Hoàn tiền thành công?            | Có → `B2_refundRecord`<br>Không → mặc định → `B2_verify`                                                                                                                                                                              |
| `B2_refundRecord`   | `B2_Lane_pay`     | Tác vụ tự động                     | Ghi khoản hoàn QR                | `B2_close`                                                                                                                                                                                                                            |
| `B2_codRefund`      | `B2_Lane_pay`     | Tác vụ người dùng                  | Hoàn COD và ghi chứng từ chi     | `B2_close`                                                                                                                                                                                                                            |
| `B2_verify`         | `B2_Lane_pay`     | Tác vụ người dùng                  | Mở hồ sơ cần xác minh            | `B2_pending`                                                                                                                                                                                                                          |
| `B2_pending`        | `B2_Lane_pay`     | Kết thúc                           | Đã chuyển kế toán xác minh       | Kết thúc                                                                                                                                                                                                                              |
| `B2_close`          | `B2_Lane_returns` | Tác vụ tự động                     | Đóng hồ sơ hàng quay về          | `B2_end`                                                                                                                                                                                                                              |
| `B2_end`            | `B2_Lane_returns` | Kết thúc                           | Đã xử lý hàng quay về            | Kết thúc                                                                                                                                                                                                                              |

## Thông điệp giữa các khung tổ chức (pool)

| Gửi từ          | Nhận tại            | Nhãn thông điệp                         |
| --------------- | ------------------- | --------------------------------------- |
| `B2_carrier`    | `B2_startFail`      | Thông báo giao thất bại hoặc bị từ chối |
| `B2_retry`      | `B2_carrier`        | Yêu cầu giao lại                        |
| `B2_carrier`    | `B2_retryResult`    | Kết quả giao lại                        |
| `B2_rto`        | `B2_carrier`        | Yêu cầu chuyển hoàn                     |
| `B2_buyer`      | `B2_startReturn`    | Yêu cầu đổi/trả sau giao                |
| `B2_rma`        | `B2_buyer`          | Hồ sơ RMA và hướng dẫn                  |
| `B2_sendRefund` | `B2_qr`             | Yêu cầu hoàn tiền                       |
| `B2_qr`         | `B2_refundResponse` | Kết quả hoàn tiền                       |

## Đối tượng dữ liệu và liên kết

| Mã đối tượng            | Nhãn hiển thị              |
| ----------------------- | -------------------------- |
| `B2_Data_Return`        | Return/RMA (hồ sơ đổi/trả) |
| `B2_Data_StockEntry`    | StockEntry (biến động tồn) |
| `B2_Data_ShipmentEvent` | ShipmentEvent (lần giao)   |
| `B2_Data_PaymentEntry`  | PaymentEntry (tiền hoàn)   |

| Từ                      | Đến                    | Ý nghĩa |
| ----------------------- | ---------------------- | ------- |
| `B2_Data_ShipmentEvent` | `B2_record`            | Đọc     |
| `B2_rma`                | `B2_Data_Return`       | Ghi     |
| `B2_restock`            | `B2_Data_StockEntry`   | Ghi     |
| `B2_refundRecord`       | `B2_Data_PaymentEntry` | Ghi     |

[Tài liệu chính BPMN](03_bpmn.md) · [Tệp nguồn BPMN 2.0](../../diagrams/bpmn_02_failed_delivery_return.bpmn)
