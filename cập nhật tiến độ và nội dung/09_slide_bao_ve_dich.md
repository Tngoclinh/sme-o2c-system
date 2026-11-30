---
marp: true
title: Order-to-Cash cho SME thương mại điện tử — biến thể II-B COD
paginate: true
---

# Từ đặt hàng đến thu tiền (Order-to-Cash) cho SME thương mại điện tử

## Biến thể II-B: nhiều đơn COD giao thất bại/hoàn

- Nhóm: …
- Học phần IT4350
- Mục tiêu: quản lý đơn–tồn–giao–tiền xuyên suốt và giải thích được mọi chênh lệch

---

# 1. Bối cảnh và vấn đề

- SME giả định: 01 website, 01 kho trung tâm, 01 ĐVVC, 100–300 đơn/ngày.
- Dữ liệu hiện nằm rời ở website, bảng tính, tin nhắn và bảng kê.
- Ba lỗi lớn: bán vượt tồn; hàng hoàn nhập sai; tiền COD thiếu/chậm nhưng không biết đơn nào.
- Phạm vi: đặt hàng, COD/QR, tồn, vận chuyển, đối soát, đổi/trả.

**Thông điệp:** “Đã giao” chưa chắc “đã nhận tiền”; “hàng đã về” chưa chắc “được bán lại”.

---

# 2. Mục tiêu và yêu cầu trọng tâm

- G-01 quản lý đơn thống nhất.
- G-02 đối soát COD ba chiều.
- G-03 quản lý hàng hoàn nhất quán.
- G-04 tồn kho chính xác.
- G-05 truy vết; G-06 dễ mở rộng.

Biến thể II-B:

- REQ-COD-01: giao thất bại → giao lại/RTO → nhận hoàn/QC.
- REQ-COD-02: COD gross theo đơn ↔ ĐVVC báo thu ↔ tiền gross chuyển về.
- REQ-COD-03: chỉ tăng tồn sau khi nhận thật và QC đạt; chống ghi trùng.

---

# 3. TOGAF: hiện trạng → kiến trúc đích

| Miền      | Hiện trạng                        | Kiến trúc đích                                  | Khoảng thiếu                                         |
| --------- | --------------------------------- | ----------------------------------------------- | ---------------------------------------------------- |
| Nghiệp vụ | Chép đơn, dò bảng kê COD          | Bàn giao đơn và xác nhận tiền về theo quy trình | Thiếu luồng bàn giao và bước kiểm tiền vào tài khoản |
| Dữ liệu   | Mã đơn, vận đơn, chứng từ rời rạc | Mã liên kết và lịch sử riêng từng loại          | Thiếu định danh và lịch sử truy vết                  |
| Ứng dụng  | Excel, tra cứu giao thủ công      | OMS, phân hệ kho, tích hợp ĐVVC và đối soát     | Thiếu kết nối và xử lý sự kiện tập trung             |
| Công nghệ | Hồ sơ nằm trên máy cá nhân        | Hạ tầng tập trung, phân quyền và sao lưu        | Thiếu kiểm soát truy cập và khôi phục                |

Lộ trình: WP-01 chuẩn hóa → WP-02 đơn/tồn → WP-03 giao/hoàn → WP-04 đối soát → WP-05 kiểm soát vận hành.

---

# 4. Động cơ (Motivation) và chiến lược (Strategy)

- Động lực (Driver): đơn online tăng, giao thất bại, lệch tồn, COD khó đối soát.
- Năng lực (Capability) cần có: điều phối đơn, kiểm soát tồn, xử lý ngoại lệ giao, QC hàng hoàn, đối soát COD, truy vết.
- Chuỗi giá trị (Value stream): tiếp nhận → xác nhận/giữ hàng → xuất/giao → xử lý hoàn → đối soát/đóng.
- Hướng chọn: chuẩn hóa trạng thái, kiến trúc gọn cho SME, tích hợp chống trùng, ledger/case cho tiền và tồn.

> Chèn hình ArchiMate động cơ (Motivation) + chiến lược (Strategy) ở đây.

---

# 5. Kiến trúc nghiệp vụ (Business Architecture)

- Vai trò: khách hàng, CSKH, kho, kế toán, chủ shop, ĐVVC, Ngân hàng/Đơn vị cung cấp thanh toán QR.
- Quy trình P1–P6: nhận đơn, giữ/xuất hàng, thanh toán, giao, hoàn/QC, đối soát.
- Dịch vụ nghiệp vụ (Business service): đặt hàng, hoàn tất đơn (fulfillment), thanh toán, theo dõi giao, đổi/trả, đối soát.
- Trạng thái Order, Payment, vận đơn (Shipment) và trả hàng (Return) được tách riêng.

> Chèn hình phối hợp quy trình nghiệp vụ (Business Process Cooperation); dùng đường Serving/Access/Triggering đúng nghĩa.

---

# 6. Application và kiến trúc dữ liệu (Data Architecture)

- Ứng dụng một khối chia phân hệ (Modular monolith) gồm Order, Inventory, Payment, vận chuyển (Shipping), trả hàng (Return), Reconciliation/Reporting.
- Bộ kết nối đơn vị vận chuyển (Carrier Adapter) và bộ kết nối thanh toán QR (QR Payment Adapter) cách ly định dạng đối tác.
- Inbox/outbox + khóa chống trùng (idempotency key) chống xử lý thông báo tự động (webhook) lặp.
- `grand total = tiền hàng + phí giao khách trả`; `order_id`/reference nối đơn–giao–tiền.
- Tiền COD chuyển về (COD remittance) và hóa đơn phí vận chuyển (carrier invoice) là hai luồng riêng; không net-off phí giao vào COD.
- Data theo ba mức: khái niệm (conceptual) → logic (logical) → PostgreSQL schema/constraint/index/backup.

> Chèn hình cách dùng ứng dụng (Application Usage) + ERD logic.

## 7. Technology triển khai

- Reverse proxy/TLS → ứng dụng một khối chia phân hệ (modular monolith) + tiến trình nền (worker) → PostgreSQL/object storage.
- Internet/VPC, HTTPS đường kết nối (path) và private DB đường kết nối được chỉ rõ.
- Dịch vụ hạ tầng: lưu giao dịch, chạy lịch thử lại (retry), log/monitor, backup/restore.
- Bản chạy thử (Prototype) dùng giả lập (mock) ĐVVC và giả lập Đơn vị QR; môi trường thật (production) đích (target) dùng bộ kết nối (adapter) thật.

Lý do chưa dùng microservice/broker: quy mô nhỏ, nhóm ít người; chưa có bằng chứng tải cần độ phức tạp đó.

---

# 8. BPMN luồng chính

**Luồng thuận lợi (Happy path) QR/COD:**

1. Khách tạo đơn và chọn COD/QR.
2. Inventory giữ chỗ nguyên tử.
3. QR intent hoặc khoản COD phải thu (COD receivable) đều bằng tổng tiền đơn (grand total); QR fee giả định bằng 0.
4. Kho đóng gói, bàn giao; ĐVVC cập nhật trạng thái.
5. Khi giao thành công, nhân viên giao hàng (shipper) thu COD thay mặt ĐVVC. Đến kỳ tháng, ĐVVC chuyển đủ COD vào tài khoản shop. Shop thanh toán hóa đơn vận chuyển riêng. Vận đơn QR có COD bằng 0.

> Chèn BPMN-01; chỉ ra pool/lane, sự kiện thông điệp (message event), điểm rẽ nhánh (gateway) và hẹn giờ (timer) QR.

---

# 9. BPMN ngoại lệ II-B

**Giao thất bại và chuyển hoàn:**

- Mỗi lần giao tạo DeliveryAttempt kèm lý do.
- Còn lượt và khách xác nhận → lên lịch giao lại.
- Hết lượt/từ chối → RTO; hàng về khu QC, chưa cộng hàng bán được.
- Scan lặp cùng tracking/RMA → no-op.
- QC đạt → nhập lại kho bán (RESTOCK); không đạt → cách ly (QUARANTINE).

> Chèn BPMN-02; nhấn mạnh REQ-COD-01 và REQ-COD-03.

---

# 10. ADR và đánh đổi (trade-off)

| Quyết định | Phương án chọn                                             | Đánh đổi                                               |
| ---------- | ---------------------------------------------------------- | ------------------------------------------------------ |
| ADR-01     | ứng dụng một khối chia phân hệ (Modular monolith)          | dễ triển khai, phải giữ ranh giới phân hệ (module)     |
| ADR-02     | giữ chỗ (Reservation) + sổ biến động tồn (stock ledger)    | đúng tồn, nhiều bút toán hơn                           |
| ADR-03     | Inbox/outbox + xử lý lặp an toàn (idempotency)             | phục hồi tốt, cần worker/monitor                       |
| ADR-04     | COD gross + hóa đơn phí vận chuyển (carrier invoice) riêng | không nhầm phí với thiếu COD; quản lý hai chu kỳ tháng |

Mỗi ADR so sánh ít nhất hai phương án và truy ngược tới NFR/risk.

---

# 11. Kiểm chứng và bản chạy thử (prototype)

- 08 rủi ro có xác suất, ảnh hưởng, người phụ trách (owner) và biện pháp.
- TC-03: 20 yêu cầu tranh 5 sản phẩm → đúng 5 thành công, tồn không âm.
- TC-06: quét hàng RTO hai lần → chỉ một lần nhận/QC/restock.
- TC-05: COD phải thu/đã thu 500k, chỉ chuyển 480k và hóa đơn (invoice) riêng 20k → vẫn mở hồ sơ (case) thiếu tiền chuyển về (remittance) 20k.
- Chạy thử (Demo): luồng QR thuận lợi (happy QR) E2E + COD giao thất bại/RTO.

> Chèn ảnh màn hình dòng thời gian (timeline) đơn, nhận hoàn và hồ sơ (case) đối soát.

---

# 12. Kết luận và bước tiếp theo

- Thiết kế bám TOGAF chọn lọc A–F và đủ các lớp ArchiMate theo bài giảng.
- Trọng tâm II-B được xử lý bằng trạng thái (state) tách biệt, chống trùng, QC trước nhập lại kho bán (restock) và đối soát COD ba chiều.
- Kiến trúc đủ gọn cho SME nhưng có bộ kết nối (adapter) và ranh giới phân hệ (module) để mở rộng.
- Bước tiếp: hoàn thiện file `.archimate`, `.bpmn`, bản chạy thử (prototype) và bằng chứng kiểm thử (test); triển khai thử (pilot) theo WP-01…WP-05.

**Câu hỏi thảo luận:** Nếu thêm ĐVVC thứ hai, thành phần nào thay đổi và phần nào giữ nguyên?
