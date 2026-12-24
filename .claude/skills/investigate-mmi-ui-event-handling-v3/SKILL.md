---
name: investigate-mmi-ui-event-handling-v3
description: "Điều tra lỗi xử lý event trên UI máy MMI; dùng tài liệu khách hàng để khoanh vùng file và xác định nhánh xử lý liên quan mà không sửa code (v3: tách từng bước thành file phase, logic giữ nguyên)."
---
# Điều tra lỗi xử lý event trên UI của máy MMI

**Quy trình: UI → `.tbl` → code xử lý event.** Từ thao tác tái hiện lỗi trên UI, dùng tên hoặc ID của nút để tìm mục tương ứng trong file `.tbl`. Mục này cho biết hàm nào được đăng ký xử lý event; đọc code của hàm để xác định nhánh thực sự chạy và đang gặp vấn đề.

## Đầu vào

Cần các thông tin đầu vào sau:

- **File yêu cầu của khách hàng:** Đường dẫn đến file mô tả vấn đề hoặc nội dung gốc được cung cấp trực tiếp. Đọc cả tài liệu đính kèm được chỉ định nếu có thông tin bổ sung về màn hình, môi trường hoặc thao tác.
- **Source dùng để điều tra:** Đường dẫn source đang có vấn đề và dùng để điều tra. Các source sử dụng chính cho việc điều tra gồm home/, home1/, home2/.
- **Vị trí lưu kết quả:** Thư mục lưu `REPORT-<DDMMYYYY>.md` và `INVESTIGATION-<DDMMYYYY>.md`.

## Phạm vi điều tra

- Phân tích yêu cầu, trích xuất thông tin dùng để tìm kiếm, khoanh vùng file và xác định event cùng nhánh xử lý liên quan đến lỗi.
- Dùng màn hình và thành phần UI làm điểm xuất phát để tìm bảng đăng ký event và code xử lý; không điều tra bố cục hay giao diện của UI.
- Dừng ở mức được yêu cầu; không sửa source.

## Trình tự thực hiện và ghi báo cáo

- [Mẫu hồ sơ điều tra](./INVESTIGATION.template.md) dùng để tạo `INVESTIGATION-<DDMMYYYY>.md`.
- [Mẫu báo cáo bàn giao](./REPORT.template.md) dùng để tạo `REPORT-<DDMMYYYY>.md`.
- Ghi **Chưa thực hiện** cho bước chưa làm và **Không thuộc phạm vi** cho bước được loại khỏi yêu cầu. Với bước đã làm nhưng chưa đủ bằng chứng, ghi kết quả đã có và phần **Chưa xác nhận**.
- Trước khi kết thúc, kiểm tra hai file nhất quán về bước tái hiện, đối tượng, kết luận và mức xác nhận; xóa chỉ dẫn mẫu khỏi kết quả.

## Quy tắc trình bày báo cáo

- **Viết bằng tiếng Việt phần mô tả thao tác, điều kiện xử lý và kết quả.** Dùng động từ chỉ đúng việc xảy ra: bấm nút, nhập vào ô, mở màn hình, đóng cửa sổ, so sánh giá trị, gọi hàm hoặc thoát khỏi hàm.
- **Giữ nguyên các thuật ngữ sau khi dùng đúng nghĩa kỹ thuật:** `source`, `event`, `handler`, `callback`, `flag`, `entry`, `flowchart`, `test case`, `request`, `response`. Không dịch `flag` thành “cờ”, `handler` thành “trình xử lý” hay `callback` thành “hàm gọi lại”. Dùng cùng một thuật ngữ cho cùng một khái niệm trong cả hai báo cáo.
- **Giữ nguyên tên trong source và chữ hiển thị trên UI.** Không dịch, viết lại tên hàm, biến, field, hằng số, ID, mã lỗi, chữ trên nút và nội dung thông báo. Khi giới thiệu một đối tượng UI, viết rõ đó là màn hình, nút, ô nhập, hộp thoại hay thông báo trước tên của nó. Nếu chưa xác nhận tên, mô tả đối tượng đã biết, không tự đặt tên.
- **Khi mô tả điều kiện trong code, dùng đúng tên trong source.** Ghi biến hoặc field được kiểm tra, giá trị hoặc hằng số được so sánh và hành vi của chương trình ở nhánh đang mô tả. Nếu code kiểm tra một flag, ghi tên flag và tên biến chứa nó; không thay bằng cách gọi chung như “flag bảo vệ”.
- **Gọi đích danh đối tượng chịu tác động.** Mở đầu từng luồng tái hiện, flowchart hoặc truy vết bằng màn hình và trạng thái trước thao tác. Khi chuyển màn hình hoặc hai màn hình cùng mở, nêu rõ nút thuộc màn hình nào và màn hình nào thay đổi. Khi callback thoát sớm, ghi sự kiện và điều kiện dẫn đến việc thoát.
- Dùng gạch đầu dòng cho các ý độc lập, đánh số khi thứ tự quan trọng và dùng đoạn ngắn để nối nguyên nhân với kết quả. Không bắt buộc mọi mục viết thành danh sách.

## Các phase

| Phase | File | Nội dung |
|---|---|---|
| 1 | [phases/phase-1.md](./phases/phase-1.md) | Bước 1. Đọc và chuẩn hóa yêu cầu khách hàng |
| 2 | [phases/phase-2.md](./phases/phase-2.md) | Bước 2. Tạo pattern từ yêu cầu và khoanh vùng file |
| 3 | [phases/phase-3.md](./phases/phase-3.md) | Bước 3. Dùng quy trình tái hiện để xác định event liên quan đến lỗi |
| 4 | [phases/phase-4.md](./phases/phase-4.md) | Bước 4. Đề xuất, đánh giá và bàn giao phương án để kiểm chứng |

- Thực hiện các phase theo thứ tự từ 1 đến 4.
- Khi bắt đầu phase nào, đọc file của phase đó.
- Làm theo mục **Điểm dừng** trong file của phase đang thực hiện trước khi chuyển sang phase tiếp theo.
- Các quy tắc chung trong `SKILL.md` này áp dụng cho mọi phase.
