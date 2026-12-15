# AI Log - Phân loại việc cần spec

## 1. Phân tích backlog

### Input
- File: `docs/backlog.md`
- Danh sách 8 việc đang chờ của web đặt phòng

### Process
Agent đọc và phân tích từng việc dựa trên quy tắc:
> "Cần spec khi có ít nhất hai cách làm hợp lý cho một tình huống và chọn sai thì khó sửa sau."

### Output
Phân loại thành 2 nhóm:
- **Cần spec (4 việc):** 2, 4, 6, 8
- **Không cần spec (4 việc):** 1, 3, 5, 7

---

## 2. Chi tiết phân loại

### Việc CẦN spec

#### Việc 2: Cho đặt phòng hộ đồng nghiệp
- **Hai cách hợp lý:**
  1. Cho gõ tên/email đồng nghiệp vào form
  2. Người đặt chỉ ghi tên mình, admin mới có quyền đặt hộ
- **Chọn sai thì hỏng:** Cấu trúc database, luồng phân quyền, lịch sử ai đặt cho ai phải thiết kế lại

#### Việc 4: Không cho đặt phòng vào cuối tuần, trừ trường hợp đặc biệt
- **Hai cách hợp lý:**
  1. Chặn hoàn toàn, admin bỏ chặn từng ca
  2. Có checkbox "Đặc biệt" để user tự tick và giải thích
  3. Phân quyền role nào được đặt cuối tuần
- **Chọn sai thì hỏng:** Nghiệp vụ duyệt/từ chối, ai quyết định "đặc biệt", quy trình phê duyệt khác nhau hoàn toàn

#### Việc 6: Tự hủy lịch nếu không ai đến
- **Hai cách hợp lý:**
  1. Hệ thống tự hủy ngay khi quá giờ 15 phút không check-in
  2. Nhắc người đặt xác nhận, nếu không phản hồi mới hủy
  3. Yêu cầu check-in bằng QR/app
- **Chọn sai thì hỏng:** Cần thêm bảng check-in, sensor phòng, hoặc quy trình xác nhận; đổi luồng thì ảnh hưởng thiết bị/thông báo

#### Việc 8: Ngừng sử dụng một phòng
- **Hai cách hợp lý:**
  1. Xóa phòng khỏi database hẳn
  2. Đánh dấu "disabled" giữ lại lịch sử
  3. Chuyển sang trạng thái "bảo trì" có thời hạn
- **Chọn sai thì hỏng:** Mất dữ liệu lịch sử, báo cáo sai, hoặc không rollback được khi phòng hoạt động lại

### Việc KHÔNG CẦN spec

#### Việc 1: Đổi chữ nút "Đặt phòng này" thành "Chọn phòng"
- Chỉ có một cách: sửa text
- Sửa lại chữ là xong

#### Việc 3: Thêm lời nhắn "Đang lưu..." khi bấm Đặt phòng
- Thêm/sửa text và hiệu ứng UI đơn giản

#### Việc 5: Sắp xếp phòng ở màn Phòng họp theo sức chứa tăng dần
- Thay đổi logic sort một chỗ trong code frontend/backend

#### Việc 7: Sửa lời báo "Thông tin chưa hợp lệ" thành câu nói rõ ô nào còn thiếu
- Cải thiện validation message, không ảnh hưởng dữ liệu hay luồng

---

## 3. Demo việc CÓ cần spec (Việc 2)

### Câu giao cho agent
```
Cho phép người dùng đặt phòng họp hộ cho đồng nghiệp. 
Cần quyết định: ai được đặt hộ ai, thông tin người thụ hưởng lưu thế nào, 
và lịch hiển thị trong calendar của ai.
```

### Quyết định của agent
Agent chọn **Cách 1**: Thêm trường "Người tham gia" (attendees)

**Thiết kế:**
- Form đặt phòng có trường nhập email đồng nghiệp
- Database lưu:
  - `booker`: người thực hiện đặt
  - `attendees`: danh sách người tham gia
- Calendar hiển thị lịch cho cả người đặt và người tham gia

**Lý do chọn cách này:**
- Linh hoạt: mọi người đều có thể đặt hộ
- Dễ trace: biết ai là người đặt, ai là người tham gia
- Phù hợp với use case thông dụng (đặt phòng team meeting)

**Các cách khác bị loại:**
- Cách 2 (chỉ admin đặt hộ): quá cứng nhắc, tăng công việc cho admin
- Nếu chọn sai phải sửa lại: schema database, logic phân quyền, UI calendar

---

## 4. Demo việc KHÔNG cần spec (Việc 5)

### Câu giao thẳng
```
Sắp xếp danh sách phòng họp theo sức chứa tăng dần trên màn hình Phòng họp.
```

### Thực hiện
Agent thực hiện ngay:
1. Tìm component hiển thị danh sách phòng
2. Thêm logic sort theo `capacity` (ASC)
3. Test: danh sách hiển thị đúng thứ tự

### Kết quả
✅ **Hoạt động tốt:**
- Phòng nhỏ hiển thị trước
- Phòng lớn hiển thị sau
- Người dùng dễ chọn phòng phù hợp

**Lý do không cần spec:**
- Chỉ có một cách làm rõ ràng
- Không ảnh hưởng dữ liệu
- Dễ test và rollback

---

## 5. Quy trình ra quyết định

### Ba câu hỏi then chốt

1. **Có ít nhất hai cách làm hợp lý cho tình huống này không?**
   - Nếu chỉ có một cách rõ ràng → **Không cần spec**
   - Nếu có nhiều cách → Tiếp tục câu 2

2. **Nếu chọn sai cách, có phải sửa lại cấu trúc dữ liệu, luồng nghiệp vụ, hoặc tích hợp hệ thống không?**
   - Nếu chỉ sửa UI/text/logic đơn giản → **Không cần spec**
   - Nếu ảnh hưởng database/business logic → Tiếp tục câu 3

3. **Quyết định này có ảnh hưởng đến nhiều bên (user, admin, hệ thống khác) hay chỉ một chỗ trong code?**
   - Nếu chỉ ảnh hưởng một chỗ, dễ rollback → **Không cần spec**
   - Nếu ảnh hưởng nhiều bên → **CẦN spec**

### Decision Tree
```
Nhiều cách làm hợp lý?
├─ Không → KHÔNG CẦN SPEC
└─ Có → Chọn sai thì hỏng gì?
    ├─ Sửa đơn giản → KHÔNG CẦN SPEC
    └─ Sửa phức tạp → CẦN SPEC
```

---

## 6. Tổng kết

### Kết quả
- **File chính:** `docs/phan-loai-spec.md`
- **Bảng phân loại:** 8/8 việc được phân loại
- **Demo CÓ spec:** Việc 2 (Đặt phòng hộ đồng nghiệp)
- **Demo KHÔNG spec:** Việc 5 (Sắp xếp phòng theo sức chứa)
- **Framework:** 3 câu hỏi quyết định

### Bài học
Viết spec cho mọi việc → lãng phí thời gian  
Không viết spec cho việc gì → dễ làm sai dữ liệu  
**→ Cần quy tắc rõ ràng để quyết định**

### Áp dụng
Trước khi bắt đầu việc mới, hỏi 3 câu:
1. Có nhiều cách làm không?
2. Chọn sai thì sửa có khó không?
3. Ảnh hưởng có rộng không?

**→ 3 câu trả lời "Có" → Viết spec trước khi code**
