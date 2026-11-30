# Bản nguyên mẫu thử nghiệm minh họa (`Prototype`)

## Bản nguyên mẫu thử nghiệm (`Prototype`) là gì?

Bản nguyên mẫu thử nghiệm (`Prototype`) là **bản thử nghiệm để chứng minh ý tưởng kiến trúc**, không phải sản phẩm hoàn chỉnh để bán hàng thật. Bản thử chỉ cần chạy được các luồng quan trọng, hiển thị đúng trạng thái và chứng minh các quy tắc như không bán vượt tồn kho (`oversell`), không ghi trùng tiền và phát hiện chênh lệch (`discrepancy`).

Trong tài liệu này:

- Phân hệ (`Module`) là phần chịu trách nhiệm một nhóm nghiệp vụ.
- Giao diện lập trình ứng dụng (`API`) là cách các màn hình/phần mềm gọi chức năng của hệ thống.
- Điểm truy cập (`Endpoint`) là một địa chỉ `API` cụ thể.
- Dịch vụ giả lập (`Mock`) là dịch vụ giả lập thay cho Ngân hàng/Đơn vị cung cấp thanh toán qua mã QR (`QR payment`) hoặc đơn vị vận chuyển (`ĐVVC`) thật.
- Dữ liệu mẫu khởi tạo sẵn (`Seed data`) là dữ liệu mẫu nạp sẵn để chạy thử (`demo`).

## 1. Mục tiêu và mục tiêu ngoài phạm vi (`non-goal`)

Bản nguyên mẫu thử nghiệm chứng minh hai lát cắt: (1) luồng QR thuận lợi (`QR happy path`) từ đơn hàng (`order`) đến bàn giao kiện hàng (`handover`); (2) thanh toán khi nhận hàng (`COD`) giao thất bại → chuyển hoàn do giao thất bại (`RTO`) → kiểm tra chất lượng (`QC`) → nhập lại hàng vào tồn có thể bán (`restock`) và hồ sơ xử lý chênh lệch (`reconciliation case`). Không xây giao diện người dùng mức sản xuất (`production UI`), tích hợp NAPAS/GHN thật, cụm dự phòng cao (`HA cluster`), sổ cái tổng hợp (`general ledger`) hay hóa đơn điện tử.

Bộ công nghệ (`Stack`) đề xuất: ứng dụng nguyên khối chia phân hệ rõ ràng (`modular monolith`) dùng FastAPI, cơ sở dữ liệu SQLite cho bản chạy thử (PostgreSQL là kiến trúc đích — `target`), giao diện HTML/Bootstrap hoặc React tối giản, Ngân hàng/Đơn vị cung cấp thanh toán QR giả lập (`mock QR Payment Provider`) và ĐVVC giả lập (`mock Carrier`), bộ lập lịch (`scheduler`) cho hộp thư gửi sự kiện (`outbox`). Hợp đồng `API` theo chuẩn OpenAPI; OpenAPI là mô tả giao diện HTTP độc lập ngôn ngữ theo [OpenAPI Specification](https://spec.openapis.org/oas/v3.1).

## 2. Phân hệ (`Module`) và dữ liệu tối thiểu

Mỗi phân hệ chỉ được tự sửa dữ liệu mà nó sở hữu. Ví dụ, phân hệ đơn hàng (`Order`) không tự trừ tồn mà phải yêu cầu phân hệ tồn kho (`Inventory`). Điều kiện bất biến (`Invariant`) là điều kiện luôn phải đúng; chẳng hạn số tồn khả dụng (`available`) không được âm.

| Phân hệ (`Module`)          | Bảng/nhóm dữ liệu chính (`aggregate`)                                                                                                                                                                                   | Điều kiện bất biến (`Invariant`)                                                                                                                                                   |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Đơn hàng (`Order`)          | Đơn hàng (`orders`), chi tiết đơn hàng (`order_lines`)                                                                                                                                                                  | `grand_total = item_subtotal - discount + customer_shipping_charge`; chuyển trạng thái (`transition`) hợp lệ                                                                       |
| Tồn kho (`Inventory`)       | Số dư tồn kho (`stock_balances`), hàng giữ chỗ (`reservations`), bút toán kho (`stock_entries`)                                                                                                                         | không âm; bút toán chỉ ghi thêm (`append-only`)                                                                                                                                    |
| Thanh toán (`Payment`)      | Khoản thanh toán (`payments`), bút toán thanh toán (`payment_entries`)                                                                                                                                                  | mã tham chiếu đối tác (`external_ref`) duy nhất theo nhà cung cấp; phí QR = 0; hóa đơn dịch vụ vận chuyển (`carrier invoice`) không nằm trong sổ cái thanh toán (`payment ledger`) |
| Vận chuyển (`Shipping`)     | Vận đơn (`shipments`), lịch sử vận chuyển (`shipment_events`)                                                                                                                                                           | sự kiện (`event`) duy nhất; trạng thái (`state`) không hoàn tác (`rollback`) bởi sự kiện cũ                                                                                        |
| Đổi/trả (`Return`)          | Phiếu đổi/trả (`returns`), hàng đổi/trả (`return_items`), kết quả kiểm hàng (`qc_results`)                                                                                                                              | nhập lại tồn (`restock`) chỉ sau đạt kiểm tra chất lượng (`QC pass`)                                                                                                               |
| Đối soát (`Reconciliation`) | Bảng kê (`statements`), dòng bảng kê (`statement_lines`), đợt chuyển trả tiền COD (`cod_remittances`), hóa đơn vận chuyển (`carrier_invoices`), khoản cửa hàng thanh toán (`shop_payments`), hồ sơ chênh lệch (`cases`) | lô/mã băm (`batch/hash`) duy nhất; tổng tiền COD thu hộ (`COD gross`) và hóa đơn tách biệt; điều chỉnh (`adjustment`) có lý do/tác nhân thực hiện (`reason/actor`)                 |
| Tích hợp (`Integration`)    | Sự kiện nhận vào (`inbox_events`), sự kiện gửi đi (`outbox_events`)                                                                                                                                                     | khóa chống trùng (`idempotency key`) duy nhất                                                                                                                                      |

Mọi bảng nghiệp vụ có mã định danh (`id`), thời điểm tạo (`created_at`), thời điểm cập nhật/phiên bản (`updated_at/version`); sự kiện/sổ cái có mã liên kết (`correlation_id`), nguồn (`source`), mã tham chiếu đối tác (`external_ref`).

## 3. Danh mục `API` (`API catalog`)

Trong bảng, `POST` thường tạo hoặc thực hiện một hành động; `GET` dùng để đọc. Mã `201` nghĩa là đã tạo thành công, `200` là xử lý thành công, còn `202` là đã nhận yêu cầu và sẽ tiếp tục xử lý nền.

### 3.1 Điểm truy cập (`Endpoint`)

| Phương thức/đường dẫn (`Method/path`)             | Vai trò (`Role`)                          | Dữ liệu yêu cầu chính (`Request`)                   | Thành công (`Success`)                              | Lỗi chính                                                                    |
| ------------------------------------------------- | ----------------------------------------- | --------------------------------------------------- | --------------------------------------------------- | ---------------------------------------------------------------------------- |
| `POST /api/orders`                                | Khách hàng/CSKH (`Customer/CS`)           | `customer`, `address`, `lines`, `payment_method`    | `201 Order`                                         | `400` sai dữ liệu đầu vào (`validation`), `409` hết tồn kho (`out-of-stock`) |
| `GET /api/orders/{id}`                            | Khách hàng/CSKH (`Customer/CS`)           | `path id`                                           | `200 OrderDetail`                                   | `403/404`                                                                    |
| `POST /api/orders/{id}/cancel`                    | Khách hàng/CSKH (`Customer/CS`)           | `reason`                                            | `200`                                               | `409` trạng thái không hợp lệ (`invalid state`)                              |
| `POST /api/orders/{id}/payments/qr-intents`       | Khách hàng (`Customer`)                   | khóa chống trùng (`idempotency key`)                | `201 QR intent`                                     | `409` trạng thái (`state`)                                                   |
| `POST /api/webhooks/qr-provider`                  | Ngân hàng/Đơn vị QR                       | `event_id`, `ref`, `amount`, `status`, `signature`  | `200` đã tiếp nhận/trùng lặp (`accepted/duplicate`) | `401` sai chữ ký (`signature`), `422` sai ánh xạ (`mapping`)                 |
| `POST /api/orders/{id}/fulfill`                   | Kho (`Warehouse`)                         | `picked lines`                                      | `202 shipment pending`                              | `403/409`                                                                    |
| `POST /api/webhooks/carrier`                      | Bên vận chuyển (`Carrier`)                | `event_id`, `tracking`, `status`, `occurred_at`     | `200`                                               | `401/422`                                                                    |
| `POST /api/returns`                               | Khách hàng/CSKH (`Customer/CS`)           | `order_id`, `type`, `lines`, `reason`               | `201 RMA`                                           | `409` không đủ điều kiện (`ineligible`)                                      |
| `POST /api/returns/{id}/receive`                  | Kho (`Warehouse`)                         | `tracking`, `received lines`                        | `200`                                               | `409` trùng lặp/không khớp (`duplicate/mismatch`)                            |
| `POST /api/returns/{id}/qc`                       | Kho (`Warehouse`)                         | `item results`, `disposition`                       | `200`                                               | `409` trạng thái (`state`)                                                   |
| `POST /api/payments/{id}/refunds`                 | Kế toán (`Accountant`)                    | `amount`, `return_id`, `reason`                     | `202`                                               | `403/409/422`                                                                |
| `POST /api/reconciliation/batches`                | Kế toán (`Accountant`)                    | `provider`, `batch_id`, `file`                      | `202`                                               | `409` trùng lặp (`duplicate`), `422` sai lược đồ (`schema`)                  |
| `POST /api/carrier-invoices`                      | Kế toán (`Accountant`)                    | `period`, `invoice_ref`, `shipment lines`, `amount` | `201 received`                                      | `409` trùng lặp (`duplicate`), `422` không khớp (`mismatch`)                 |
| `POST /api/carrier-invoices/{id}/approve-payment` | Kế toán/Chủ cửa hàng (`Accountant/Owner`) | `evidence`, `bank_ref`                              | `200 paid`                                          | `403/409`                                                                    |
| `GET /api/reconciliation/cases`                   | Kế toán/Chủ cửa hàng (`Accountant/Owner`) | `status`, `aging`                                   | `200 paged list`                                    | `403`                                                                        |
| `POST /api/reconciliation/cases/{id}/resolve`     | Kế toán (`Accountant`)                    | `resolution`, `evidence`, `adjustment`              | `200`                                               | `403/409`                                                                    |
| `GET /api/reports/o2c`                            | Chủ cửa hàng/Kế toán (`Owner/Accountant`) | `date range`                                        | `200 metrics`                                       | `403`                                                                        |
| `GET /health`                                     | Công khai/nội bộ (`Public/internal`)      | —                                                   | `200`                                               | `503` phụ thuộc không sẵn sàng (`dependency`)                                |

### 3.2 Ví dụ tạo đơn

```json
{
  "customer": { "name": "Nguyen An", "phone": "0900000000" },
  "shipping_address": { "line1": "1 Dai Co Viet", "city": "Ha Noi" },
  "payment_method": "QR",
  "customer_shipping_charge": 20000,
  "lines": [{ "sku": "HOME-SET-01", "quantity": 2, "unit_price": 140000 }]
}
```

```json
{
  "id": "ord_001",
  "status": "PENDING_PAYMENT",
  "payment_status": "PENDING",
  "reservation_id": "res_001",
  "item_subtotal": 280000,
  "customer_shipping_charge": 20000,
  "grand_total": 300000,
  "currency": "VND",
  "correlation_id": "cor_001"
}
```

### 3.3 Quy chuẩn cấu trúc thông báo lỗi (`Error contract`)

Quy chuẩn thông báo lỗi (`Error contract`) là khuôn thống nhất cho lỗi. Nhờ có mã lỗi (`code`), giao diện biết cần hiện thông báo nào; nhờ có mã liên kết (`correlation_id`), kỹ thuật viên có thể tìm đúng chuỗi nhật ký (`log`) của yêu cầu bị lỗi.

```json
{
  "error": {
    "code": "INVENTORY_INSUFFICIENT",
    "message": "Không đủ tồn khả dụng cho SKU HOME-SET-01",
    "details": { "sku": "HOME-SET-01", "requested": 2, "available": 1 },
    "correlation_id": "cor_001"
  }
}
```

Quy ước: `400` dữ liệu đầu vào sai; `401` chưa/xác thực thông báo tự động (`callback`) sai; `403` thiếu quyền; `404` không tồn tại hoặc không được thấy; `409` xung đột trạng thái/chống trùng lặp/tồn kho (`state/idempotency/tồn`); `422` dữ liệu truyền tải (`payload`) đúng JSON nhưng sai nghiệp vụ/ánh xạ (`mapping`); `429` vượt giới hạn tần suất (`rate limit`); `500` lỗi nội bộ; `503` phụ thuộc không sẵn sàng. Không trả vết ngăn xếp (`stack trace`) hay dữ liệu định danh cá nhân (`PII`) trong thông báo lỗi.

## 4. Giao diện giả lập (`Mock UI`)

Màn hình không dùng một trạng thái chung vì “đơn hàng”, “tiền”, “vận chuyển” và “đổi trả” có thể đang ở các giai đoạn khác nhau. Ví dụ hàng đã giao nhưng tiền COD vẫn chưa chuyển về cửa hàng.

| Màn hình                                       | Vai trò (`Role`)          | Thành phần bắt buộc                                                                                                                                                                                                                                                       |
| ---------------------------------------------- | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Bảng điều khiển tổng quan (`Dashboard O2C`)    | Chủ cửa hàng (`Owner`)    | số đơn hàng (`orders`), tỷ lệ giao thành công/giao thất bại/chuyển hoàn/trả hàng (`delivered/failure/RTO/return rate`), tuổi công nợ COD (`COD aging`), QR đã quyết toán (`QR settled`), hồ sơ chênh lệch đang mở (`open cases`)                                          |
| Chi tiết đơn hàng (`Order detail`)             | CSKH/Kho (`CS/Warehouse`) | dòng thời gian riêng (`timeline`) cho Đơn hàng/Thanh toán/Vận chuyển/Đổi trả (`Order/Payment/Shipment/Return`); mã liên kết/mã tham chiếu đối tác (`correlation/external refs`); thao tác theo trạng thái (`actions`)                                                     |
| Tồn kho (`Inventory`)                          | Kho (`Warehouse`)         | tồn thực tế/tồn khả dụng/đang giữ/chờ kiểm tra chất lượng/khu cách ly (`on-hand/available/reserved/QC/quarantine`) và lịch sử bút toán tồn (`stock-entry history`)                                                                                                        |
| Đổi/trả và kiểm tra chất lượng (`Return & QC`) | CSKH/Kho (`CS/Warehouse`) | kiểm tra điều kiện (`eligibility`), phiếu đổi/trả (`RMA`), quét mã vận đơn (`scan tracking`), kết quả kiểm hàng từng dòng (`item QC`), nhập lại tồn/cách ly/đổi hàng (`restock/quarantine/exchange`)                                                                      |
| Khu vực đối soát (`Reconciliation workbench`)  | Kế toán (`Accountant`)    | tổng tiền COD thu hộ dự kiến/đã thu/đã chuyển trả (`COD gross expected/collected/remitted`); QR dự kiến/đã thanh toán/ngân hàng (`QR expected/paid/bank`); hóa đơn vận chuyển (`carrier invoice`) ở thẻ riêng; hồ sơ lệch/bằng chứng/phê duyệt (`case/evidence/approval`) |
| Giám sát tích hợp (`Integration monitor`)      | IT                        | trạng thái hộp thư nhận/gửi (`inbox/outbox status`), số lần thử lại (`retry count`), lỗi gần nhất (`last error`), thao tác phát lại (`replay`) có phân quyền                                                                                                              |

Giao diện người dùng (`UI`) không gộp một nhãn trạng thái (`badge`) duy nhất cho toàn bộ đơn hàng; hiển thị bốn nhãn riêng cho Đơn hàng, Thanh toán, Vận chuyển và Đổi trả (`Order`, `Payment`, `Shipment` và `Return`) để tránh trạng thái mâu thuẫn.

## 5. Kịch bản chạy thử (`Demo`)

### DEMO-01 — Luồng QR thuận lợi (`QR happy path`)

1. Nạp dữ liệu mẫu (`Seed`) mã sản phẩm (`SKU`) số lượng `10`; tạo đơn hàng (`order`) số lượng `2` bằng phương thức QR.
2. Kiểm tra Đơn hàng ở trạng thái `PENDING_PAYMENT`, bản ghi giữ chỗ (`Reservation`) ở trạng thái `ACTIVE`, tồn khả dụng (`available`) còn `8`.
3. Kiểm tra tổng tiền hàng (`item subtotal`) `280000`, phí giao hàng thu khách `20000`, tổng đơn (`grand total`) và yêu cầu thanh toán QR (`QR intent`) đều bằng `300000`.
4. Ngân hàng/Đơn vị cung cấp thanh toán QR giả lập (`Mock`) gửi thông báo tự động (`callback`) hợp lệ hai lần; giao diện cho thấy Thanh toán `PAID` `300000`, phí QR bằng `0` và chỉ một bút toán thanh toán (`PaymentEntry`) có hiệu lực.
5. Kho thực hiện hoàn tất đơn (`fulfill`); hộp thư gửi (`outbox`) gọi ĐVVC giả lập (`mock carrier`); vận đơn (`shipment`) có mã vận đơn (`tracking`), `COD amount = 0`, trạng thái `HANDED_OVER`; bản ghi giữ chỗ `COMMITTED`.
6. Nhập bảng kê Đơn vị QR + tiền ngân hàng `300000`; lô đối soát (`batch`) ở trạng thái `MATCHED`, không có hồ sơ chênh lệch (`case`).

### DEMO-02 — COD thất bại/chuyển hoàn (`RTO`) và chênh lệch (`discrepancy`)

1. Tạo đơn hàng COD `A` có tiền hàng `280000` + phí giao hàng thu khách `20000`; hoàn tất đơn (`fulfill`) với số tiền COD dự kiến (`expected COD`) và `shipment.cod_amount` đều bằng `300000`.
2. Tạo đơn hàng COD `B` rồi cho ĐVVC gửi thông báo giao thất bại (`delivery_failed`) hai lần; lần đầu thử lại (`retry`), lần hai chuyển hoàn (`RETURNING`); gửi lặp sự kiện (`event`) để chứng minh xử lý lặp an toàn (`idempotency`).
3. Kho nhận hàng chuyển hoàn (`RTO`) của `B`, đạt kiểm tra chất lượng (`QC pass`); một dòng `RETURN_TO_QC`, một dòng `RESTOCK`; COD dự kiến của `B` đóng ở trạng thái chưa thu (`UNCOLLECTED`).
4. Nhân viên giao hàng giao `A` thành công và thu `300000` từ khách thay mặt ĐVVC. Cuối tháng, nhập bảng kê đã thu `300000` của `A` nhưng ngân hàng mới nhận `280000`; đồng thời nhập hóa đơn vận chuyển (`CarrierInvoice`) `20000` ở luồng riêng. Bộ xử lý vẫn tạo hồ sơ thiếu chuyển trả (`MISSING_REMITTANCE_20000`), không lấy hóa đơn bù vào COD.
5. Khi ĐVVC chuyển bù `20000`, hồ sơ chênh lệch (`case`) COD được đóng. Kế toán kiểm tra `CarrierInvoice` theo mã vận đơn/biểu phí (`tracking/biểu phí`), phê duyệt và cửa hàng thanh toán `20000` bằng mã tham chiếu ngân hàng (`bank reference`) riêng.

## 6. Bảo mật và dữ liệu chạy thử

- Vai trò (`Role`): `customer`, `cs`, `warehouse`, `accountant`, `owner`, `it_admin`.
- Kiểm tra phân quyền theo đối tượng/chức năng (`object/function authorization`) theo chuẩn bảo mật `API` (`OWASP API Security Top 10 2023`); CSKH không được điều chỉnh số liệu (`adjustment`), kho không được hoàn tiền (`refund`), khách hàng chỉ thấy đơn hàng của mình.
- Thông báo tự động (`Callback`) giả lập từ Đơn vị QR/ĐVVC dùng mã xác thực chữ ký điện tử (`HMAC header`) + dấu thời gian (`timestamp`); khóa bí mật (`secret`) đặt trong biến môi trường (`environment`); kiểm thử phát lại (`replay`) và chữ ký sai (`signature sai`).
- Dữ liệu chạy thử là dữ liệu giả, không dùng số điện thoại/địa chỉ thật; nhật ký (`log`) che giấu số điện thoại/địa chỉ/mã xác thực (`mask phone/address/token`).

## 7. Danh sách tiêu chí nghiệm thu (`Acceptance checklist`)

- Giao diện tài liệu `API` (`Swagger/OpenAPI`) mở được; các ví dụ yêu cầu (`request`) chạy được.
- Kịch bản `DEMO-01` và `DEMO-02` có ảnh chụp/video/nhật ký (`log`) và mã truy vết (`ID`).
- Các trường hợp kiểm thử `TC-02`, `TC-03`, `TC-05`, `TC-06`, `TC-07` đạt (`pass`) tự động.
- Số dư tồn kho/thanh toán (`Balance inventory/payment`) khớp trước và sau từng kịch bản chạy thử.
- Có hướng dẫn đặt lại dữ liệu mẫu (`reset seed data`); không cần triển khai môi trường sản xuất thật (`production deployment`).
