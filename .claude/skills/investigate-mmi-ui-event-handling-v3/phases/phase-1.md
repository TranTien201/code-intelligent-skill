# Bước 1. Đọc và chuẩn hóa yêu cầu khách hàng

## Đầu vào

- File yêu cầu của khách hàng và tài liệu đính kèm được chỉ định.

## Điều kiện tiên quyết

- Đã có đủ các thông tin ở mục [Đầu vào](../SKILL.md#đầu-vào) chung của skill.

## Công việc thực hiện

### Bước 1.1. Đọc tài liệu gốc

- Đọc nội dung khách hàng cung cấp, từ TXT, email, Excel và các tài liệu đính kèm liên quan. Nếu có nhiều nguồn, đối chiếu chúng; nếu có mâu thuẫn, ghi rõ nội dung và vị trí của từng nguồn.
- Tóm tắt yêu cầu bằng tiếng Việt. Giữ nguyên tên màn hình, nhãn UI, tên phím và thông báo lỗi để dùng làm từ khóa ở Bước 2. Ghi vị trí trong tài liệu gốc để đối chiếu khi cần.

### Bước 1.2. Chuẩn hóa nội dung

- **Hiện tượng:** Thông tin nhận diện (mã yêu cầu, máy/thiết bị, sản phẩm/module, phiên bản), màn hình, thành phần UI, thao tác phát sinh lỗi, kết quả thực tế và kết quả mong đợi.
- **Quy trình tái hiện:** Ghi điều kiện phát sinh, trạng thái ban đầu và đánh số các bước theo đúng thứ tự thao tác, dùng mẫu bên dưới. Giữ số bước để đối chiếu trong quá trình điều tra và báo cáo.
- **Ghi chú trong tài liệu:** Ghi cách tránh, cách khôi phục, phạm vi ảnh hưởng, ảnh hoặc log đính kèm, tài liệu tham chiếu và thông tin bổ sung nếu có.
- **Thông tin còn thiếu:** Chỉ ghi những thông tin còn thiếu ảnh hưởng đến cách tái hiện hoặc nhận biết lỗi. Bỏ qua các chi tiết không ảnh hưởng. Việc có cần hỏi lại hay không được quyết định ở Bước 1.3.
- **Suy luận:** Chỉ ghi diễn giải cần thiết và có căn cứ từ input, nêu rõ căn cứ và gửi develop xác nhận riêng trước khi tiếp tục sang Bước 2.

### Bước 1.3. Kiểm tra thông tin trước khi sang Bước 2

- **Xác định các bước tái hiện từ toàn bộ input khách hàng:** Nếu không có mục tái hiện riêng nhưng phần Hiện tượng hoặc tài liệu đính kèm đã mô tả đủ thao tác và thứ tự, dùng thông tin đó để lập các bước đánh số.
- **Tiếp tục nếu lập được luồng tái hiện chính:** Xác định được điểm bắt đầu (màn hình, đối tượng hoặc trạng thái), thao tác hoặc sự kiện dẫn đến lỗi, và dấu hiệu nhận biết lỗi. **Hỏi lại nếu chưa lập được luồng tái hiện chính hoặc chưa biết cách nhận ra lỗi:**
  + Chỉ dùng `questions/step-1.md` khi gặp các vấn đề sau:
    - Chưa rõ bắt đầu từ màn hình nào hoặc trong trạng thái nào.
    - Chưa rõ thao tác hoặc sự kiện dẫn đến lỗi.
    - Chưa rõ thứ tự thao tác.
    - Chưa rõ cần quan sát gì để biết lỗi đã xảy ra.
    - Hai tài liệu mô tả khác nhau về cùng một bước tái hiện.
  + Không dùng `questions/step-1.md` khi các thông tin còn thiếu không ảnh hưởng đến cách tái hiện hoặc nhận biết lỗi.

## Lưu ý

- Bảng tái hiện chỉ ghi cách thao tác mà khách hàng dùng để mô tả lỗi. Cách thao tác khác ghi vào **Ghi chú trong tài liệu**, trừ khi có căn cứ cho thấy hai cách tương đương.
- Không tự thêm thao tác hoặc điều kiện tái hiện mà tài liệu không nêu. Nếu thiếu thông tin cần để tái hiện hoặc nhận biết lỗi, hỏi lại theo Bước 1.3.

## Ghi báo cáo

**Ghi vào hồ sơ điều tra (`INVESTIGATION`):**

- Bản mô tả yêu cầu và bảng tái hiện đã chuẩn hóa.
- Căn cứ từ tài liệu.
- Các câu hỏi cần làm rõ và những nội dung đã được xác nhận.

**Ghi vào báo cáo bàn giao (`REPORT`):**

- Bảng tái hiện đã chuẩn hóa.
- Dấu hiệu nhận biết lỗi: cần quan sát gì, thực tế xảy ra gì và kết quả mong đợi là gì.

**Cách trình bày — Bảng tái hiện:**

| Bước | Màn hình | Trạng thái trước | Thao tác | Quan sát | Kết quả thực tế | Kết quả mong đợi |
| ------ | ---------- | -------------------- | --------- | --------- | ------------------- | -------------------- |

Mỗi hàng chỉ điền một trong hai cột **Thao tác** và **Quan sát**. Cột **Quan sát** ghi cần nhìn đối tượng hoặc trạng thái nào, không ghi thay kết quả. Nếu kết quả đã nằm ở hàng quan sát kế tiếp, không lặp ở hàng thao tác.

## Điểm dừng

- **Khi đã hỏi lại, tạm dừng tại Bước 1 để chờ phản hồi:** Cập nhật mô tả yêu cầu và bảng tái hiện trước khi sang Bước 2.
- **Xác nhận các bước tái hiện:** Sau khi ghi kết quả Bước 1, gửi liên kết đến bảng tái hiện trong hồ sơ điều tra để develop đọc, xác nhận các bước đã đúng hoặc chỉ ra bước cần chỉnh trước khi sang Bước 2.
