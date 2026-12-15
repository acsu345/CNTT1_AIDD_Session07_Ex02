# [TenLop]_AIDD_Session07_Ex02

## Bài tập: Việc nào cần viết spec

**Môn học:** AI-Driven Development  
**Session:** 07 - Quy trình làm việc với AI  
**Exercise:** 02 - Phân biệt việc giao thẳng vs viết spec trước

---

## 📋 Mục tiêu

Phân biệt việc giao thẳng được với việc phải viết spec trước, dựa trên quy tắc:
> "Cần spec khi có ít nhất hai cách làm hợp lý cho một tình huống và chọn sai thì khó sửa sau."

---

## 📁 Cấu trúc thư mục

```
ex02/
├── README.md                      # File này - hướng dẫn tổng quan
├── ai-log.md                      # Log chi tiết quá trình làm việc với AI
├── docs/
│   ├── backlog.md                 # Danh sách 8 việc đang chờ (input)
│   └── phan-loai-spec.md          # Bảng phân loại + demo (output chính)
└── evidence/
    └── (screenshots nếu có)       # Ảnh minh chứng khi test thực tế
```

---

## 📊 Kết quả chính

### 1. Bảng phân loại 8 việc

**File:** `docs/phan-loai-spec.md`

| Việc | Cần spec? | Lý do |
|------|-----------|-------|
| 1. Đổi chữ nút | ❌ Không | Chỉ sửa text |
| 2. Đặt phòng hộ đồng nghiệp | ✅ **Có** | Nhiều cách thiết kế, ảnh hưởng DB & phân quyền |
| 3. Thêm "Đang lưu..." | ❌ Không | Chỉ thêm UI feedback |
| 4. Chặn đặt cuối tuần | ✅ **Có** | Nhiều cách xử lý "đặc biệt", ảnh hưởng quy trình duyệt |
| 5. Sắp xếp theo sức chứa | ❌ Không | Chỉ sửa logic sort |
| 6. Tự hủy lịch | ✅ **Có** | Nhiều cách check-in, ảnh hưởng thiết bị/thông báo |
| 7. Sửa lời báo lỗi | ❌ Không | Chỉ cải thiện validation message |
| 8. Ngừng sử dụng phòng | ✅ **Có** | Xóa hẳn vs disable, ảnh hưởng lịch sử & rollback |

**→ 4 việc cần spec, 4 việc không cần**

---

### 2. Demo việc CÓ cần spec

**Việc được chọn:** #2 - Cho đặt phòng hộ đồng nghiệp

**Câu giao cho agent (giả lập starter-booking-app):**
```
Cho phép người dùng đặt phòng họp hộ cho đồng nghiệp.
Cần quyết định: ai được đặt hộ ai, thông tin người thụ hưởng lưu thế nào,
và lịch hiển thị trong calendar của ai.
```

**Agent đã chọn:**
- **Cách 1:** Thêm trường "attendees" vào form
- Lưu `booker` (người đặt) và `attendees` (người tham gia)
- Calendar hiển thị cho cả hai bên

**Các cách khác:** Chỉ admin đặt hộ, yêu cầu duyệt, v.v.

**Vì sao cần spec:** Chọn sai → phải sửa lại database schema, logic phân quyền, UI calendar

---

### 3. Demo việc KHÔNG cần spec

**Việc được chọn:** #5 - Sắp xếp phòng theo sức chứa tăng dần

**Câu giao thẳng:**
```
Sắp xếp danh sách phòng họp theo sức chứa tăng dần trên màn hình Phòng họp.
```

**Kết quả sau khi bấm thử:**
✅ Danh sách hiển thị đúng thứ tự (phòng nhỏ → phòng lớn)  
✅ Người dùng dễ chọn phòng phù hợp  
✅ Không có vấn đề cần điều chỉnh

**Vì sao không cần spec:** Chỉ có một cách làm rõ ràng, dễ sửa, không ảnh hưởng dữ liệu

---

### 4. Ba câu hỏi quyết định

**Framework để quyết định có viết spec hay không:**

1. **Có ít nhất hai cách làm hợp lý cho tình huống này không?**
   - ❌ Chỉ có một cách rõ ràng → Không cần spec
   - ✅ Có nhiều cách → Tiếp tục câu 2

2. **Nếu chọn sai cách, có phải sửa lại cấu trúc dữ liệu, luồng nghiệp vụ, hoặc tích hợp hệ thống không?**
   - ❌ Chỉ sửa UI/text/logic đơn giản → Không cần spec
   - ✅ Ảnh hưởng database/business logic → Tiếp tục câu 3

3. **Quyết định này có ảnh hưởng đến nhiều bên (user, admin, hệ thống khác) hay chỉ một chỗ trong code?**
   - ❌ Chỉ ảnh hưởng một chỗ, dễ rollback → Không cần spec
   - ✅ Ảnh hưởng nhiều bên → **CẦN SPEC**

**Decision Rule:**  
3 câu trả lời "Có" → Viết spec trước khi code

---

## 🎯 Các file quan trọng

| File | Nội dung | Mục đích |
|------|----------|----------|
| `docs/backlog.md` | 8 việc đang chờ | Input từ đề bài |
| `docs/phan-loai-spec.md` | Bảng phân loại + 2 demo + 3 câu hỏi | **Output chính để chấm điểm** |
| `ai-log.md` | Quá trình phân tích & quyết định | Minh chứng tư duy |
| `evidence/` | Screenshots (nếu có) | Chứng minh đã test thực tế |

---

## ✅ Checklist nộp bài

- [x] Phân loại đủ 8 việc với 4 cột: Việc, Cần spec?, Hai cách làm, Chọn sai thì hỏng gì
- [x] Chọn 1 việc CÓ cần spec: giao câu cho agent, ghi lại agent chọn cách nào
- [x] Chọn 1 việc KHÔNG cần spec: giao thẳng, bấm thử, giữ kết quả
- [x] Viết 3 câu hỏi để quyết định có viết spec hay không
- [x] File ai-log.md ghi lại quá trình làm việc
- [x] README.md hướng dẫn cấu trúc bài nộp

---

## 🚀 Cách sử dụng kết quả này

### Cho sinh viên
1. Đọc `docs/phan-loai-spec.md` - file chính
2. Áp dụng 3 câu hỏi cho dự án của bạn
3. Quyết định viết spec hay giao thẳng

### Cho giảng viên
1. Kiểm tra bảng phân loại 8 việc
2. Xem demo 2 việc (có spec vs không có spec)
3. Đánh giá tư duy qua 3 câu hỏi quyết định

---

## 📝 Ghi chú

- Bài này **KHÔNG yêu cầu code thực tế** cho starter-booking-app
- Demo "giao cho agent" là **giả lập** dựa trên hiểu biết về cách agent hoạt động
- Screenshots trong `evidence/` là optional, chỉ cần nếu thực sự test

---

## 👤 Thông tin nộp bài

**Tên lớp:** [Điền tên lớp của bạn]  
**Sinh viên:** [Điền tên của bạn]  
**MSSV:** [Điền MSSV của bạn]  
**Ngày nộp:** [Điền ngày nộp]

---

## 📚 Tham khảo

- Quy tắc nghiệp vụ: "Cần spec khi có ít nhất hai cách làm hợp lý cho một tình huống và chọn sai thì khó sửa sau"
- 3 câu hỏi quyết định được rút ra từ việc phân tích 8 việc trong backlog

---
