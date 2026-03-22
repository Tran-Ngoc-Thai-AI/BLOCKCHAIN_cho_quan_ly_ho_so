# BÀI TOÁN DEMO: THIẾT KẾ HỆ THỐNG LƯU TRỮ DỮ LIỆU BẤT BIẾN (IMMUTABLE DATABASE)

## DỰA TRÊN BLOCKCHAIN CHO QUẢN LÝ HỒ SƠ

---

## 1) MỤC TIÊU DEMO

* Lưu vết bất biến các thay đổi của hồ sơ (tạo mới, cập nhật, phê duyệt, thu hồi).
* Đảm bảo tính toàn vẹn dữ liệu: mọi sửa đổi đều có bằng chứng (hash, chữ ký).
* Truy vết lịch sử: xem dòng thời gian phiên bản của một hồ sơ.
* Hỗ trợ kiểm toán: chứng minh dữ liệu không bị sửa trái phép.

---

## 2) GIẢ ĐỊNH & PHẠM VI

* Demo quy mô nhỏ (vài loại hồ sơ, vài người dùng).
* Blockchain dạng permissioned (nội bộ) để kiểm soát quyền.
* Dữ liệu lớn (file scan, ảnh, PDF) lưu off-chain; chỉ lưu hash + metadata on-chain.

---

## 3) KIẾN TRÚC ĐỀ XUẤT (HYBRID ON-CHAIN / OFF-CHAIN)

### UI / Web App

* Nhập hồ sơ
* Xem lịch sử
* Xác minh tính toàn vẹn

### API Gateway / Backend

* Xác thực / Ủy quyền (RBAC: cán bộ nhập, trưởng phòng duyệt, kiểm toán)
* Tạo hash dữ liệu hồ sơ + file đính kèm
* Ghi giao dịch lên blockchain

### Blockchain Network (Permissioned)

* Smart contract quản lý Record Version + nhật ký thay đổi

### Off-chain Storage

* CSDL quan hệ / NoSQL cho dữ liệu nghiệp vụ (bản hiện tại)
* Object storage cho file (PDF, ảnh)

### Audit / Verifier

* Công cụ đối soát: tính hash lại và so sánh với hash trên chain

---

## 4) MÔ HÌNH DỮ LIỆU (GỢI Ý)

### 4.1 Bảng/Hồ sơ nghiệp vụ (Off-chain)

* RECORD_ID (UUID)
* TYPE (loại hồ sơ)
* CURRENT_VERSION
* CURRENT_PAYLOAD (JSON)
* STATUS (DRAFT / SUBMITTED / APPROVED / REVOKED)
* UPDATED_AT
* UPDATED_BY

---

### 4.2 Dữ liệu On-chain (Smart Contract)

```json
RecordVersion {
  record_id: string,
  version: int,
  payload_hash: bytes32,
  attachment_hash: bytes32,
  action: string, // CREATE / UPDATE / APPROVE / REVOKE
  actor: string,
  timestamp: uint,
  prev_tx: bytes32
}
```

---

## 5) LUỒNG NGHIỆP VỤ CHÍNH

### 5.1 Tạo mới hồ sơ

1. User nhập dữ liệu → Backend chuẩn hóa JSON
2. Tính hash(payload) + hash(attachment)
3. Lưu DB off-chain (version = 1)
4. Ghi RecordVersion lên blockchain

### 5.2 Cập nhật hồ sơ

1. Lấy version hiện tại → +1
2. Lưu bản mới vào DB off-chain
3. Ghi RecordVersion mới lên chain (`prev_tx` trỏ bản trước)

### 5.3 Duyệt hồ sơ

* Chuyển trạng thái → APPROVED
* Ghi giao dịch với `action = APPROVE`

### 5.4 Thu hồi / Hủy

* Chuyển trạng thái → REVOKED
* Ghi giao dịch với `action = REVOKE`

### 5.5 Xác minh tính toàn vẹn

1. Lấy dữ liệu từ DB off-chain
2. Hash lại
3. So sánh với hash on-chain
4. Nếu khớp → dữ liệu không bị sửa

---

## 6) SMART CONTRACT API (GỢI Ý)

```ts
createRecord(record_id, payload_hash, attachment_hash)

updateRecord(record_id, payload_hash, attachment_hash, prev_tx)

approveRecord(record_id, prev_tx)

revokeRecord(record_id, prev_tx)

getRecordHistory(record_id)
```

---

## 7) KỊCH BẢN DEMO

* Kịch bản 1: Tạo hồ sơ + xem lịch sử
* Kịch bản 2: Cập nhật nhiều lần → kiểm tra chain history
* Kịch bản 3: Sửa DB off-chain → verify báo sai lệch
* Kịch bản 4: Duyệt / thu hồi → hiển thị audit trail

---

## 8) ĐIỂM NHẤN TRÌNH BÀY

* Tính bất biến: không sửa được dữ liệu cũ
* Tính toàn vẹn: kiểm tra bằng hash
* Tính minh bạch: lịch sử rõ ràng
* Tính riêng tư: chỉ lưu hash

---

## 9) STACK CÔNG NGHỆ THAM KHẢO

* Blockchain: Hyperledger Fabric / Quorum
* Smart contract: Chaincode / Solidity
* Backend: Node.js / .NET
* Database: PostgreSQL / MongoDB
* Storage: MinIO / S3

---

## 10) SƠ ĐỒ KIẾN TRÚC

```
USER → WEB APP → BACKEND/API → (DB OFF-CHAIN + FILE STORAGE)
                               → BLOCKCHAIN NETWORK

VERIFIER → BACKEND → BLOCKCHAIN + DB
```
