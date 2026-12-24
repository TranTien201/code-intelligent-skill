# Bước 2. Tạo pattern từ yêu cầu và khoanh vùng file

## Đầu vào

- Kết quả đã chuẩn hóa ở Bước 1: **Hiện tượng**, **Quy trình tái hiện** và **Ghi chú trong tài liệu**.
- Các thư mục source đã cung cấp.

## Điều kiện tiên quyết

- Develop đã xác nhận các bước tái hiện ở Bước 1.

## Công việc thực hiện

### Bước 2.1. Chuyển kết quả bước 1 thành từ khóa tìm kiếm

| Thông tin từ bước 1                                | Pattern cần lấy                                                                                       | Nơi tìm ưu tiên                                                                                                                      |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Thông tin nhận diện trong **Hiện tượng**   | Tên máy/thiết bị, sản phẩm/module, phiên bản, mã yêu cầu                                     | Tên thư mục/file, cấu hình hoặc chú thích; không phụ thuộc vào mã yêu cầu.                                                |
| Vị trí và biểu hiện trong **Hiện tượng** | Tên màn hình, nhãn điều khiển, tiêu đề hộp thoại, nguyên văn thông báo                  | Tài nguyên ngôn ngữ và file định nghĩa UI; kiểm tra vai trò nếu nhiều nơi có cùng nhãn.                                  |
| Từng bước trong **Quy trình tái hiện**     | Thành phần được thao tác, tên phím, trạng thái trước/sau, hành vi thực tế và mong đợi | Bảng đăng ký event, ánh xạ phím hoặc source xử lý trong module đã khoanh vùng. Gắn từ khóa với số bước tương ứng. |
| **Ghi chú trong tài liệu**                    | Tên khác của màn hình, thông tin môi trường, phím hoặc đường thao tác khác              | Dùng để thu hẹp phạm vi hoặc kiểm tra nhánh riêng; không thay thế thao tác chính.                                           |

### Bước 2.2. Tìm theo thứ tự UI → bảng đăng ký → hàm xử lý

1. **Khoanh thư mục:** Dùng `rg --files` hoặc glob để kiểm tra tên file/thư mục trong tất cả thư mục source đã cung cấp. Lọc theo máy/module hoặc tên màn hình; không giả định thư mục nào chứa code, tài nguyên hay cấu hình trước khi kiểm tra.
2. **Tìm UI:** Dùng `rg -l -F` để lọc file theo chuỗi chính xác, `rg -n -F` để lấy dòng khớp và `-g` để giới hạn theo loại file thực tế. Đọc vài dòng bằng `-C 3` khi cần nối nhãn với tên hoặc ID của điều khiển. Nếu không tìm thấy nhãn, thử tài nguyên ngôn ngữ khác, tên module, ID có ký tự ASCII hoặc kiểm tra mã hóa của file ứng viên. Có thể dùng `grep` tương đương nếu không có `rg`.
3. **Tìm bảng đăng ký event:** Tìm chính xác tên hoặc ID điều khiển trong file `.tbl`. Kiểm tra dòng nào khớp với màn hình và thành phần UI, rồi ghi lại tên event, tên hàm được gọi và ID cửa sổ con nếu có.
4. **Tìm file xử lý:** Tìm định nghĩa hàm theo tên lấy từ bảng đăng ký. Ghi `file:dòng` cho định nghĩa UI, chỗ đăng ký và hàm xử lý.

## Lưu ý

- Bắt đầu bằng từ khóa cụ thể nhất. Khi tìm được ID nhãn, ID điều khiển, ID cửa sổ hoặc tên hàm, dùng chính xác các ID/tên đó cho truy vấn tiếp theo. Không tìm từ mô tả hành vi chung trên toàn bộ source.
- Ưu tiên source và tài nguyên văn bản, chỉ mở log hoặc file build (trường hợp develop có cung cấp) khi cần đối chiếu bằng chứng cụ thể. Không cần tạo index riêng cho quy trình mặc định.

## Ghi báo cáo

**Ghi vào hồ sơ điều tra (`INVESTIGATION`):**

- Ghi bảng `số bước tái hiện | UI và ID (file:dòng) | bảng đăng ký event (file:dòng) | hàm xử lý (file:dòng)` trong hồ sơ điều tra.

**Ghi vào báo cáo bàn giao (`REPORT`):**

- Không ghi thêm ở bước này.

**Cách trình bày:**

- Ghi rõ mục nào chưa xác nhận thay vì điền theo tên file hoặc tên hàm suy đoán.

## Điểm dừng

- Nếu yêu cầu chỉ là tìm file liên quan, dừng tại đây; không đọc cả thân hàm.
- Nếu còn điểm cần xác nhận, dừng ở Bước 2 và chờ develop duyệt. Chỉ sang Bước 3 khi develop xác nhận hoặc đồng ý tiếp tục dù điểm đó vẫn chưa rõ.
