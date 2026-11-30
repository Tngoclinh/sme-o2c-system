# BPMN-01 – Đặt hàng, thanh toán COD/QR và giao hàng

## Đầu ra cần tạo

Tạo tệp draw.io chỉnh sửa được. Trả XML hoàn chỉnh có gốc `mxfile` để lưu dưới đuôi `.drawio`. Dùng ký hiệu BPMN, nhãn tiếng Việt, nền trắng và viền tối. Bố trí luồng chính từ trái sang phải. Dùng các mã trong bảng để định danh và nối đúng phần tử, lấy nhãn hiển thị từ cột tương ứng.

Dùng mũi tên liền cho thứ tự công việc trong Shop SME, đường đứt có vòng tròn rỗng ở nguồn và mũi tên rỗng ở đích cho thông điệp giữa các khung tổ chức (pool), đường chấm cho liên kết dữ liệu. Vẽ cổng XOR hình thoi có dấu X, cổng dựa trên sự kiện nối trực tiếp tới sự kiện chờ, sự kiện thông điệp có phong bì, sự kiện thời gian có đồng hồ và sự kiện kết thúc có viền dày. Đánh dấu nhánh mặc định theo bảng.

Đặt nhánh COD và QR thành hai hàng trong làn Thanh toán. Đặt đường QR hết hạn gần sự kiện đồng hồ, phần đóng gói và giao hàng ở phía phải.

## Logic nghiệp vụ theo trình tự

1. Khách gửi đơn. Shop kiểm tra thông tin, kiểm tra tồn và giữ hàng. Nếu giữ không đủ, dừng ở «Đơn hết tồn» trước bước thanh toán.
2. Tổng tiền khách trả gồm tiền hàng sau giảm giá và phí vận chuyển thu khách. Với COD, ghi số dự kiến thu bằng tổng đơn. Ví dụ tổng 300.000 đồng thì ĐVVC thu đúng 300.000 đồng khi giao.
3. Với QR, đơn vị QR tạo mã theo tổng đơn. Shop hiển thị mã và chờ xác nhận hợp lệ hoặc hết hạn. Xác nhận hợp lệ thì ghi đã thanh toán. Hết hạn trước thì hủy đơn và giải phóng giữ chỗ. Phí QR giả định bằng 0 và vận đơn QR có COD bằng 0 đồng.
4. Hai nhánh gặp ở bước xác nhận đơn. Kho đóng gói, shop gửi yêu cầu tạo vận đơn và chờ mã, rồi kho bàn giao kiện và ghi xuất kho. Shop nhận kết quả từ ĐVVC.
5. Giao thành công thì ghi kết quả và số COD ĐVVC báo đã thu nếu có. Xác nhận tiền thực chuyển thuộc BPMN-03. Giao thất bại thì lưu lần giao và kết thúc tại điểm chuyển BPMN-02.

## Khung tổ chức (Pool) và làn công việc

| Mã khung tổ chức (pool) | Tên hiển thị                            | Cách vẽ                                                                    |
| ----------------------- | --------------------------------------- | -------------------------------------------------------------------------- |
| `B1_shop`               | Shop SME                                | Khung tổ chức (Pool) có các làn bên dưới                                   |
| `B1_buyer`              | Khách hàng                              | Khung tổ chức (Pool) bên ngoài dạng hộp đen, thông điệp nối vào đường biên |
| `B1_qr`                 | Ngân hàng/Đơn vị cung cấp thanh toán QR | Khung tổ chức (Pool) bên ngoài dạng hộp đen, thông điệp nối vào đường biên |
| `B1_carrier`            | Đơn vị vận chuyển                       | Khung tổ chức (Pool) bên ngoài dạng hộp đen, thông điệp nối vào đường biên |

| Mã làn          | Tên làn trong Shop SME |
| --------------- | ---------------------- |
| `B1_Lane_order` | Tiếp nhận đơn          |
| `B1_Lane_stock` | Kho                    |
| `B1_Lane_pay`   | Thanh toán             |
| `B1_Lane_ship`  | Điều phối vận chuyển   |

## Danh sách nút và thứ tự nối

Mỗi mục trong cột **Nối tiếp đến** là một mũi tên liền từ nút hiện tại tới nút đích. Giữ nhãn điều kiện, các điểm hợp nhánh và những đường quay lại theo đúng bảng.

| Mã nút           | Làn             | Loại phần tử BPMN                  | Nhãn trên sơ đồ               | Nối tiếp đến                                              |
| ---------------- | --------------- | ---------------------------------- | ----------------------------- | --------------------------------------------------------- |
| `B1_start`       | `B1_Lane_order` | Bắt đầu nhận thông điệp            | Đã nhận đơn                   | `B1_validate`                                             |
| `B1_validate`    | `B1_Lane_order` | Tác vụ tự động                     | Kiểm tra và ghi đơn           | `B1_reserve`                                              |
| `B1_reserve`     | `B1_Lane_stock` | Tác vụ tự động                     | Kiểm tra và giữ hàng          | `B1_stockOk`                                              |
| `B1_stockOk`     | `B1_Lane_stock` | Cổng XOR                           | Giữ hàng được?                | Có → `B1_method`<br>Không → mặc định → `B1_noStock`       |
| `B1_noStock`     | `B1_Lane_stock` | Kết thúc                           | Đơn hết tồn                   | Kết thúc                                                  |
| `B1_method`      | `B1_Lane_pay`   | Cổng XOR                           | Phương thức thanh toán?       | COD → `B1_expected`<br>QR → `B1_requestQr`                |
| `B1_expected`    | `B1_Lane_pay`   | Tác vụ tự động                     | Ghi số COD dự kiến thu        | `B1_confirm`                                              |
| `B1_requestQr`   | `B1_Lane_pay`   | Tác vụ gửi                         | Yêu cầu tạo mã QR             | `B1_gotQr`                                                |
| `B1_gotQr`       | `B1_Lane_pay`   | Sự kiện trung gian nhận thông điệp | Đã nhận mã QR                 | `B1_showQr`                                               |
| `B1_showQr`      | `B1_Lane_pay`   | Tác vụ gửi                         | Hiển thị QR cho khách         | `B1_waitQr`                                               |
| `B1_waitQr`      | `B1_Lane_pay`   | Cổng dựa trên sự kiện              | Chờ thanh toán hoặc hết hạn   | `B1_paid`<br>`B1_expired`                                 |
| `B1_paid`        | `B1_Lane_pay`   | Sự kiện trung gian nhận thông điệp | Đã xác nhận thanh toán QR     | `B1_postQr`                                               |
| `B1_expired`     | `B1_Lane_pay`   | Sự kiện trung gian chờ thời gian   | Hết hạn QR                    | `B1_cancel`                                               |
| `B1_cancel`      | `B1_Lane_pay`   | Tác vụ tự động                     | Hủy đơn và giải phóng giữ chỗ | `B1_endExpired`                                           |
| `B1_endExpired`  | `B1_Lane_pay`   | Kết thúc                           | Đơn QR hết hạn                | Kết thúc                                                  |
| `B1_postQr`      | `B1_Lane_pay`   | Tác vụ tự động                     | Ghi nhận đã thanh toán QR     | `B1_confirm`                                              |
| `B1_confirm`     | `B1_Lane_order` | Tác vụ tự động                     | Xác nhận đơn                  | `B1_pack`                                                 |
| `B1_pack`        | `B1_Lane_stock` | Tác vụ thủ công                    | Lấy và đóng gói hàng          | `B1_shipRequest`                                          |
| `B1_shipRequest` | `B1_Lane_ship`  | Tác vụ gửi                         | Gửi yêu cầu tạo vận đơn       | `B1_tracking`                                             |
| `B1_tracking`    | `B1_Lane_ship`  | Sự kiện trung gian nhận thông điệp | Đã nhận mã vận đơn            | `B1_handover`                                             |
| `B1_handover`    | `B1_Lane_stock` | Tác vụ thủ công                    | Bàn giao kiện và ghi xuất kho | `B1_delivery`                                             |
| `B1_delivery`    | `B1_Lane_ship`  | Sự kiện trung gian nhận thông điệp | Đã nhận kết quả giao          | `B1_deliveryOk`                                           |
| `B1_deliveryOk`  | `B1_Lane_ship`  | Cổng XOR                           | Giao thành công?              | Có → `B1_recordGood`<br>Không → mặc định → `B1_recordBad` |
| `B1_recordGood`  | `B1_Lane_ship`  | Tác vụ tự động                     | Ghi đã giao và COD đã thu     | `B1_endGood`                                              |
| `B1_endGood`     | `B1_Lane_ship`  | Kết thúc                           | Đơn đã giao                   | Kết thúc                                                  |
| `B1_recordBad`   | `B1_Lane_ship`  | Tác vụ tự động                     | Ghi lần giao thất bại         | `B1_endBad`                                               |
| `B1_endBad`      | `B1_Lane_ship`  | Kết thúc                           | Chuyển BPMN-02                | Kết thúc                                                  |

## Thông điệp giữa các khung tổ chức (pool)

| Gửi từ           | Nhận tại      | Nhãn thông điệp           |
| ---------------- | ------------- | ------------------------- |
| `B1_buyer`       | `B1_start`    | Đơn hàng                  |
| `B1_requestQr`   | `B1_qr`       | Yêu cầu tạo QR            |
| `B1_qr`          | `B1_gotQr`    | Mã QR và tham chiếu       |
| `B1_showQr`      | `B1_buyer`    | Mã QR cho khách           |
| `B1_qr`          | `B1_paid`     | Kết quả thanh toán QR     |
| `B1_shipRequest` | `B1_carrier`  | Yêu cầu vận đơn và số COD |
| `B1_carrier`     | `B1_tracking` | Mã vận đơn                |
| `B1_carrier`     | `B1_delivery` | Kết quả giao và số COD    |

## Đối tượng dữ liệu và liên kết

| Mã đối tượng            | Nhãn hiển thị            |
| ----------------------- | ------------------------ |
| `B1_Data_Order`         | Order (đơn hàng)         |
| `B1_Data_Reservation`   | Giữ chỗ (Reservation)    |
| `B1_Data_Shipment`      | Vận đơn (Shipment)       |
| `B1_Data_ShipmentEvent` | ShipmentEvent (lần giao) |
| `B1_Data_PaymentEntry`  | PaymentEntry (QR đã trả) |

| Từ              | Đến                     | Ý nghĩa |
| --------------- | ----------------------- | ------- |
| `B1_validate`   | `B1_Data_Order`         | Ghi     |
| `B1_reserve`    | `B1_Data_Reservation`   | Ghi     |
| `B1_postQr`     | `B1_Data_PaymentEntry`  | Ghi     |
| `B1_recordGood` | `B1_Data_Shipment`      | Ghi     |
| `B1_recordBad`  | `B1_Data_ShipmentEvent` | Ghi     |

[Tài liệu chính BPMN](03_bpmn.md) · [Tệp nguồn BPMN 2.0](../../diagrams/bpmn_01_order_payment_fulfillment.bpmn)
