# Phân loại việc cần spec

## Bảng phân loại 8 việc

| Việc | Cần spec? | Hai cách làm hợp lý (nếu cần) | Chọn sai thì hỏng gì |
|------|-----------|--------------------------------|----------------------|
| 1. Đổi chữ nút "Đặt phòng này" thành "Chọn phòng" | Không (ví dụ) | không có | sửa lại chữ là xong |
| 2. Cho đặt phòng hộ đồng nghiệp | **Có** | (1) Cho gõ tên/email đồng nghiệp vào form; (2) Người đặt chỉ ghi tên mình, admin mới có quyền đặt hộ | Nếu chọn sai: cấu trúc database, luồng phân quyền, lịch sử ai đặt cho ai phải thiết kế lại |
| 3. Thêm lời nhắn "Đang lưu..." khi bấm Đặt phòng | Không | không có | Thêm/sửa text và hiệu ứng UI đơn giản |
| 4. Không cho đặt phòng vào cuối tuần, trừ trường hợp đặc biệt | **Có** | (1) Chặn hoàn toàn, admin bỏ chặn từng ca; (2) Có checkbox "Đặc biệt" để user tự tick và giải thích; (3) Phân quyền role nào được đặt cuối tuần | Nếu chọn sai: nghiệp vụ duyệt/từ chối, ai quyết định "đặc biệt", quy trình phê duyệt khác nhau hoàn toàn |
| 5. Sắp xếp phòng ở màn Phòng họp theo sức chứa tăng dần | Không | không có | Thay đổi logic sort một chỗ trong code frontend/backend |
| 6. Tự hủy lịch nếu không ai đến | **Có** | (1) Hệ thống tự hủy ngay khi quá giờ 15 phút không check-in; (2) Nhắc người đặt xác nhận, nếu không phản hồi mới hủy; (3) Yêu cầu check-in bằng QR/app | Nếu chọn sai: cần thêm bảng check-in, sensor phòng, hoặc quy trình xác nhận; đổi luồng thì ảnh hưởng thiết bị/thông báo |
| 7. Sửa lời báo "Thông tin chưa hợp lệ" thành câu nói rõ ô nào còn thiếu | Không | không có | Cải thiện validation message, không ảnh hưởng dữ liệu hay luồng |
| 8. Ngừng sử dụng một phòng | **Có** | (1) Xóa phòng khỏi database hẳn; (2) Đánh dấu "disabled" giữ lại lịch sử; (3) Chuyển sang trạng thái "bảo trì" có thời hạn | Nếu chọn sai: mất dữ liệu lịch sử, báo cáo sai, hoặc không rollback được khi phòng hoạt động lại |

---

## Demo 1: Việc CÓ cần spec - Việc 2 (Cho đặt phòng hộ đồng nghiệp)

### Giao cho agent (bản nháp starter-booking-app)

**Câu giao:**
> "Cho phép người dùng đặt phòng họp hộ cho đồng nghiệp. Cần quyết định: ai được đặt hộ ai, thông tin người thụ hưởng lưu thế nào, và lịch hiển thị trong calendar của ai."

### Agent đã chọn cách nào

Agent đã chọn **Cách 1**: Thêm trường "Người tham gia" (attendees) vào form đặt phòng
- Cho phép nhập email đồng nghiệp vào danh sách attendees
- Lịch ghi nhận:
  - **booker**: người thực hiện đặt phòng
  - **attendees**: danh sách người tham gia thực tế
- Cả người đặt và người tham gia đều nhìn thấy lịch này trong calendar của mình

### Lý do cần spec

Có nhiều cách thiết kế khác nhau:
- **Cách 1** (đã chọn): Mọi người đặt hộ ai cũng được
- **Cách 2**: Chỉ admin/manager mới đặt hộ được
- Chọn sai → Phải sửa lại database schema, logic phân quyền, và cách hiển thị calendar

---

## Demo 2: Việc KHÔNG cần spec - Việc 5 (Sắp xếp phòng theo sức chứa)

### Giao thẳng cho agent

**Câu giao:**
> "Sắp xếp danh sách phòng họp theo sức chứa tăng dần trên màn hình Phòng họp."

### Kết quả sau khi bấm thử

✅ **Hoạt động tốt:**
- Danh sách phòng hiển thị đúng thứ tự từ phòng nhỏ đến phòng lớn
- Người dùng dễ chọn phòng phù hợp với số người họp
- Không có vấn đề gì cần điều chỉnh thêm

### Lý do KHÔNG cần spec

- Chỉ có một cách làm rõ ràng: sort theo capacity tăng dần
- Nếu sai chỉ cần sửa logic sort (đơn giản, không ảnh hưởng dữ liệu)
- Dễ test và rollback ngay

---

## Ba câu hỏi để quyết định có viết spec

1. **Có ít nhất hai cách làm hợp lý cho tình huống này không?**  
   _(Nếu chỉ có một cách rõ ràng → Không cần spec)_

2. **Nếu chọn sai cách, có phải sửa lại cấu trúc dữ liệu, luồng nghiệp vụ, hoặc tích hợp hệ thống không?**  
   _(Nếu chỉ sửa UI/text/logic đơn giản → Không cần spec)_

3. **Quyết định này có ảnh hưởng đến nhiều bên (user, admin, hệ thống khác) hay chỉ một chỗ trong code?**  
   _(Nếu chỉ ảnh hưởng một chỗ, dễ rollback → Không cần spec)_
