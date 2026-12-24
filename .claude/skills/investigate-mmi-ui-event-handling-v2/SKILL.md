---
name: investigate-mmi-ui-event-handling-v2
description: Điều tra lỗi xử lý event trên UI máy MMI; dùng tài liệu khách hàng để khoanh vùng file và xác định nhánh xử lý liên quan mà không sửa code.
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

## Bước 1. Đọc và chuẩn hóa yêu cầu khách hàng

### Đầu vào

- File yêu cầu của khách hàng và tài liệu đính kèm được chỉ định.

### Điều kiện tiên quyết

- Đã có đủ các thông tin ở mục [Đầu vào](#đầu-vào) chung của skill.

### Công việc thực hiện

#### Bước 1.1. Đọc tài liệu gốc

- Đọc nội dung khách hàng cung cấp, từ TXT, email, Excel và các tài liệu đính kèm liên quan. Nếu có nhiều nguồn, đối chiếu chúng; nếu có mâu thuẫn, ghi rõ nội dung và vị trí của từng nguồn.
- Tóm tắt yêu cầu bằng tiếng Việt. Giữ nguyên tên màn hình, nhãn UI, tên phím và thông báo lỗi để dùng làm từ khóa ở Bước 2. Ghi vị trí trong tài liệu gốc để đối chiếu khi cần.

#### Bước 1.2. Chuẩn hóa nội dung

- **Hiện tượng:** Thông tin nhận diện (mã yêu cầu, máy/thiết bị, sản phẩm/module, phiên bản), màn hình, thành phần UI, thao tác phát sinh lỗi, kết quả thực tế và kết quả mong đợi.
- **Quy trình tái hiện:** Ghi điều kiện phát sinh, trạng thái ban đầu và đánh số các bước theo đúng thứ tự thao tác, dùng mẫu bên dưới. Giữ số bước để đối chiếu trong quá trình điều tra và báo cáo.
- **Ghi chú trong tài liệu:** Ghi cách tránh, cách khôi phục, phạm vi ảnh hưởng, ảnh hoặc log đính kèm, tài liệu tham chiếu và thông tin bổ sung nếu có.
- **Thông tin còn thiếu:** Chỉ ghi những thông tin còn thiếu ảnh hưởng đến cách tái hiện hoặc nhận biết lỗi. Bỏ qua các chi tiết không ảnh hưởng. Việc có cần hỏi lại hay không được quyết định ở Bước 1.3.
- **Suy luận:** Chỉ ghi diễn giải cần thiết và có căn cứ từ input, nêu rõ căn cứ và gửi develop xác nhận riêng trước khi tiếp tục sang Bước 2.

#### Bước 1.3. Kiểm tra thông tin trước khi sang Bước 2

- **Xác định các bước tái hiện từ toàn bộ input khách hàng:** Nếu không có mục tái hiện riêng nhưng phần Hiện tượng hoặc tài liệu đính kèm đã mô tả đủ thao tác và thứ tự, dùng thông tin đó để lập các bước đánh số.
- **Tiếp tục nếu lập được luồng tái hiện chính:** Xác định được điểm bắt đầu (màn hình, đối tượng hoặc trạng thái), thao tác hoặc sự kiện dẫn đến lỗi, và dấu hiệu nhận biết lỗi. **Hỏi lại nếu chưa lập được luồng tái hiện chính hoặc chưa biết cách nhận ra lỗi:**
  + Chỉ dùng `questions/step-1.md` khi gặp các vấn đề sau:
    - Chưa rõ bắt đầu từ màn hình nào hoặc trong trạng thái nào.
    - Chưa rõ thao tác hoặc sự kiện dẫn đến lỗi.
    - Chưa rõ thứ tự thao tác.
    - Chưa rõ cần quan sát gì để biết lỗi đã xảy ra.
    - Hai tài liệu mô tả khác nhau về cùng một bước tái hiện.
  + Không dùng `questions/step-1.md` khi các thông tin còn thiếu không ảnh hưởng đến cách tái hiện hoặc nhận biết lỗi.

### Lưu ý

- Bảng tái hiện chỉ ghi cách thao tác mà khách hàng dùng để mô tả lỗi. Cách thao tác khác ghi vào **Ghi chú trong tài liệu**, trừ khi có căn cứ cho thấy hai cách tương đương.
- Không tự thêm thao tác hoặc điều kiện tái hiện mà tài liệu không nêu. Nếu thiếu thông tin cần để tái hiện hoặc nhận biết lỗi, hỏi lại theo Bước 1.3.

### Ghi báo cáo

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

### Điểm dừng

- **Khi đã hỏi lại, tạm dừng tại Bước 1 để chờ phản hồi:** Cập nhật mô tả yêu cầu và bảng tái hiện trước khi sang Bước 2.
- **Xác nhận các bước tái hiện:** Sau khi ghi kết quả Bước 1, gửi liên kết đến bảng tái hiện trong hồ sơ điều tra để develop đọc, xác nhận các bước đã đúng hoặc chỉ ra bước cần chỉnh trước khi sang Bước 2.

## Bước 2. Tạo pattern từ yêu cầu và khoanh vùng file

### Đầu vào

- Kết quả đã chuẩn hóa ở Bước 1: **Hiện tượng**, **Quy trình tái hiện** và **Ghi chú trong tài liệu**.
- Các thư mục source đã cung cấp.

### Điều kiện tiên quyết

- Develop đã xác nhận các bước tái hiện ở Bước 1.

### Công việc thực hiện

#### Bước 2.1. Chuyển kết quả bước 1 thành từ khóa tìm kiếm

| Thông tin từ bước 1                                | Pattern cần lấy                                                                                       | Nơi tìm ưu tiên                                                                                                                      |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Thông tin nhận diện trong **Hiện tượng**   | Tên máy/thiết bị, sản phẩm/module, phiên bản, mã yêu cầu                                     | Tên thư mục/file, cấu hình hoặc chú thích; không phụ thuộc vào mã yêu cầu.                                                |
| Vị trí và biểu hiện trong **Hiện tượng** | Tên màn hình, nhãn điều khiển, tiêu đề hộp thoại, nguyên văn thông báo                  | Tài nguyên ngôn ngữ và file định nghĩa UI; kiểm tra vai trò nếu nhiều nơi có cùng nhãn.                                  |
| Từng bước trong **Quy trình tái hiện**     | Thành phần được thao tác, tên phím, trạng thái trước/sau, hành vi thực tế và mong đợi | Bảng đăng ký event, ánh xạ phím hoặc source xử lý trong module đã khoanh vùng. Gắn từ khóa với số bước tương ứng. |
| **Ghi chú trong tài liệu**                    | Tên khác của màn hình, thông tin môi trường, phím hoặc đường thao tác khác              | Dùng để thu hẹp phạm vi hoặc kiểm tra nhánh riêng; không thay thế thao tác chính.                                           |

#### Bước 2.2. Tìm theo thứ tự UI → bảng đăng ký → hàm xử lý

1. **Khoanh thư mục:** Dùng `rg --files` hoặc glob để kiểm tra tên file/thư mục trong tất cả thư mục source đã cung cấp. Lọc theo máy/module hoặc tên màn hình; không giả định thư mục nào chứa code, tài nguyên hay cấu hình trước khi kiểm tra.
2. **Tìm UI:** Dùng `rg -l -F` để lọc file theo chuỗi chính xác, `rg -n -F` để lấy dòng khớp và `-g` để giới hạn theo loại file thực tế. Đọc vài dòng bằng `-C 3` khi cần nối nhãn với tên hoặc ID của điều khiển. Nếu không tìm thấy nhãn, thử tài nguyên ngôn ngữ khác, tên module, ID có ký tự ASCII hoặc kiểm tra mã hóa của file ứng viên. Có thể dùng `grep` tương đương nếu không có `rg`.
3. **Tìm bảng đăng ký event:** Tìm chính xác tên hoặc ID điều khiển trong file `.tbl`. Kiểm tra dòng nào khớp với màn hình và thành phần UI, rồi ghi lại tên event, tên hàm được gọi và ID cửa sổ con nếu có.
4. **Tìm file xử lý:** Tìm định nghĩa hàm theo tên lấy từ bảng đăng ký. Ghi `file:dòng` cho định nghĩa UI, chỗ đăng ký và hàm xử lý.

### Lưu ý

- Bắt đầu bằng từ khóa cụ thể nhất. Khi tìm được ID nhãn, ID điều khiển, ID cửa sổ hoặc tên hàm, dùng chính xác các ID/tên đó cho truy vấn tiếp theo. Không tìm từ mô tả hành vi chung trên toàn bộ source.
- Ưu tiên source và tài nguyên văn bản, chỉ mở log hoặc file build (trường hợp develop có cung cấp) khi cần đối chiếu bằng chứng cụ thể. Không cần tạo index riêng cho quy trình mặc định.

### Ghi báo cáo

**Ghi vào hồ sơ điều tra (`INVESTIGATION`):**

- Ghi bảng `số bước tái hiện | UI và ID (file:dòng) | bảng đăng ký event (file:dòng) | hàm xử lý (file:dòng)` trong hồ sơ điều tra.

**Ghi vào báo cáo bàn giao (`REPORT`):**

- Không ghi thêm ở bước này.

**Cách trình bày:**

- Ghi rõ mục nào chưa xác nhận thay vì điền theo tên file hoặc tên hàm suy đoán.

### Điểm dừng

- Nếu yêu cầu chỉ là tìm file liên quan, dừng tại đây; không đọc cả thân hàm.
- Nếu còn điểm cần xác nhận, dừng ở Bước 2 và chờ develop duyệt. Chỉ sang Bước 3 khi develop xác nhận hoặc đồng ý tiếp tục dù điểm đó vẫn chưa rõ.

## Bước 3. Dùng quy trình tái hiện để xác định event liên quan đến lỗi

### Đầu vào

- Các bước tái hiện đã đánh số ở Bước 1 và các file UI, bảng đăng ký event, file xử lý đã tìm ở Bước 2.

### Điều kiện tiên quyết

- Không còn điểm cần xác nhận ở Bước 2, hoặc develop đã xác nhận hay đồng ý tiếp tục.

### Công việc thực hiện

1. **Phân biệt thao tác và quan sát.** Với mỗi thao tác, ghi màn hình, thành phần UI, thao tác và trạng thái ngay trước đó. Nếu bước chỉ yêu cầu quan sát, không tìm event riêng; dùng kết quả quan sát để đối chiếu với thao tác trước đó.
2. **Tìm event cho từng thao tác theo thứ tự UI → `.tbl` → code xử lý.** Dùng tên hoặc ID của thành phần UI để tìm dòng đăng ký trong file `.tbl`, rồi đọc hàm được đăng ký. Một thao tác có thể đi qua nhiều event; chỉ ghi các event giúp giải thích kết quả. Nếu cùng một nút được thao tác nhiều lần, kiểm tra riêng từng lần vì trạng thái trước thao tác có thể khác.
3. **Đối chiếu code với hiện tượng.** Với mỗi event liên quan, ghi điều kiện quyết định nhánh xử lý và code thực sự làm gì. Nếu hành vi mong đợi không xảy ra, kiểm tra hàm thực hiện hành vi đó **không được gọi**, **được gọi nhưng thoát sớm**, hay **đi theo nhánh khác**. Nếu source chưa đủ để phân biệt, ghi rõ điều gì chưa xác nhận.
4. **Truy tiếp khi handler chưa giải thích đủ hiện tượng.** Khi yêu cầu là xác định nguyên nhân gốc, nếu handler đã tìm được chưa giải thích đầy đủ kết quả quan sát, tiếp tục lần theo phần code thực sự quyết định kết quả, kể cả logic dùng chung ngoài module đang điều tra. Đối chiếu trạng thái trước và sau thao tác, dữ liệu được truyền giữa các hàm và điều kiện chọn nhánh.
5. **Chỉ ra event nào giải thích lỗi và cách kiểm tra lại.** Ghi `file:dòng` cho định nghĩa UI, dòng đăng ký event và đoạn code quyết định kết quả. Phân biệt event tạo trạng thái ban đầu với event trực tiếp giải thích hiện tượng lỗi. Nếu chỉ đọc source, ghi rõ chưa xác nhận bằng chạy thực tế.

### Lưu ý

- Chỉ kết luận nguyên nhân khi bằng chứng giải thích được cả hành vi đã xảy ra và vì sao hành vi mong đợi không xảy ra. Nếu chưa đủ bằng chứng, ghi rõ mắt xích còn thiếu và cách xác minh.

### Ghi báo cáo

**Ghi vào hồ sơ điều tra (`INVESTIGATION`):**

- Hướng dẫn lần theo source.
- Kết luận nguyên nhân gốc.

**Ghi vào báo cáo bàn giao (`REPORT`):**

- Viết một phần giải thích ngắn và một flowchart.

#### Cách trình bày hồ sơ điều tra — Hướng dẫn lần theo source

- Mở đầu bằng màn hình, trạng thái và thao tác đã được đánh số. Nêu chỗ develop mới nên mở source trước.
- Viết theo từng câu hỏi cần trả lời, theo thứ tự xử lý: **mở chỗ nào → kiểm tra giá trị hoặc điều kiện gì → xác định được điều gì**. Dẫn `file:dòng` ngay cạnh nhận định nó chứng minh; không gom tên hàm và số dòng thành một danh sách rời.
- Phân biệt **đã xác nhận từ source**, **đã xác nhận khi chạy** và **còn là giả thuyết**. Với giả thuyết, ghi bằng chứng còn thiếu và cách xác minh.

#### Cách trình bày hồ sơ điều tra — Kết luận nguyên nhân gốc

- **Vị trí gây lỗi:** Nêu thành phần, cấu hình hoặc nhánh logic gây lỗi, kèm `file:dòng`.
- **Cơ chế gây lỗi:** Giải thích vì sao logic đó tạo ra kết quả thực tế và vì sao kết quả mong đợi không xảy ra. Phân biệt nơi tạo ra lỗi với event trực tiếp bộc lộ lỗi nếu chúng khác nhau.
- **Bằng chứng đối chiếu:** Dẫn về các bước tái hiện hoặc bước xử lý tương ứng trong hồ sơ điều tra, không lặp lại toàn bộ bằng chứng.
- **Mức xác nhận:** Ghi rõ kết luận dựa trên source hay đã được kiểm chứng khi chạy. Nếu chưa đủ bằng chứng, ghi **“Chưa xác định được nguyên nhân gốc”**, kèm mắt xích còn thiếu và cách xác minh.

#### Cách trình bày báo cáo bàn giao — Giải thích nguyên nhân

Không viết thêm mục kết luận lặp lại cùng nguyên nhân. Các vị trí source và bằng chứng chi tiết nằm trong hồ sơ điều tra.

- Viết một đoạn ngắn hoặc các ý có liên kết nhân quả. Nói rõ develop làm gì để tái hiện và hệ thống xử lý ra sao. Giữ nguyên tên hiển thị, mã lỗi và giá trị kỹ thuật cần để hiểu vấn đề.
- Không dùng cụm **“ca lỗi”**. Ghi thẳng thao tác hoặc điều kiện liên quan. Dùng **“bước tái hiện”** cho thao tác hoặc quan sát của develop, và **“bước xử lý”** cho phần hệ thống thực hiện.

**Khi đã xác định được nguyên nhân gốc:**

- **Điều kiện phát sinh lỗi:** Nêu thao tác tái hiện và trạng thái của hệ thống ngay trước khi lỗi xuất hiện. Phân biệt thao tác tạo điều kiện phát sinh lỗi với đoạn code gây lỗi.
- **Nguyên nhân gốc:** Nói rõ hệ thống nhận dữ liệu gì, xử lý sai hoặc thiếu kiểm tra gì, và vì sao cách xử lý đó không cho ra kết quả mong đợi. Không thay lời giải thích bằng danh sách tên hàm.
- **Kết quả quan sát trên MMI:** Nối cơ chế với bước quan sát trong bảng tái hiện; không chép lại cả hai cột kết quả. Nếu kết quả mong đợi do người điều tra suy ra, ghi rõ là **suy luận**.
- **Mức xác nhận:** Ghi rõ nguyên nhân được xác định từ code hay đã kiểm tra khi chạy. Tách riêng những chi tiết chưa xác nhận, không trình bày chúng như sự việc đã xảy ra.

**Khi chưa xác định được nguyên nhân gốc:**

- Mở đầu bằng **“Chưa xác định được nguyên nhân gốc”**.
- **Hiện tượng đã ghi nhận:** Nêu thao tác, kết quả thực tế và kết quả mong đợi. Ghi rõ hiện tượng do khách hàng báo hay đã tự tái hiện.
- **Đã điều tra đến đâu:** Nêu bước xử lý cuối cùng đã xác nhận và hệ thống làm gì tại đó. Phân biệt code **có thể** đi vào một nhánh với việc **đã xác nhận** nhánh đó chạy khi lỗi xảy ra.
- **Vì sao chưa thể điều tra tiếp:** Nêu thông tin còn thiếu và điều gì chưa xác định được vì thiếu thông tin đó. Phân biệt **chưa biết code xử lý tiếp ở đâu** với **đã biết các nhánh trong code nhưng chưa biết nhánh nào thực sự chạy**.
- **Thông tin cần hỗ trợ:** Nêu cụ thể develop cần bổ sung gì, lấy ở bước nào và thông tin đó giúp xác định điều gì. Nếu cần quyền, công cụ hoặc môi trường riêng để kiểm tra, ghi rõ điều kiện cần có.

#### Cách trình bày báo cáo bàn giao — Flowchart

- Bắt đầu ở màn hình develop mở để tái hiện, nêu trạng thái ban đầu rồi chỉ rõ nút, ô nhập hoặc mục cần thao tác. Sau mỗi thao tác, chỉ ghi thay đổi về trạng thái hoặc dữ liệu có ảnh hưởng đến kết quả.
- **Thao tác:** Gắn nhãn **Thao tác** khi develop thực hiện một việc. Viết bằng động từ cụ thể như **bấm**, **chọn**, **mở** hoặc **xóa**.
- **Quan sát:** Gắn nhãn **Quan sát** khi develop chỉ nhìn hoặc ghi nhận kết quả, **không có thao tác mới**. Viết thẳng kết quả quan sát được. Nếu kết quả đó chính là lỗi, dùng nhãn **⚠ Biểu hiện lỗi** thay cho **Quan sát**.
- **Nội dung từng ô:** Gọi rõ nút, cửa sổ hoặc dữ liệu đang được xử lý. Nói rõ develop làm gì hoặc chương trình làm gì. Dùng cùng một cách gọi ở các ô liên tiếp nếu vẫn nói về cùng một đối tượng. Không dùng cách gọi mơ hồ thay cho hành vi cụ thể.
- Ở ô điều kiện, viết thành **câu hỏi cụ thể**: chương trình kiểm tra đối tượng hoặc giá trị nào? Vẽ các nhánh tương ứng với từng kết quả kiểm tra. Trên mũi tên, ghi kết quả kiểm tra; ở ô kế tiếp, ghi chương trình làm gì vì kết quả đó. Nếu tên biến, thuộc tính hoặc hằng số quyết định nhánh, ghi đúng tên trong code thay vì dùng cách gọi chung chung. Chỉ vẽ những nhánh có căn cứ trong code; không thêm nhánh cho đủ hình và không vẽ hành vi đề xuất như thể code hiện tại đã có.
- Dùng cùng số hiệu với phần truy vết trong hồ sơ điều tra. Nếu một bước tái hiện có nhiều bước xử lý, thêm chữ cái sau số bước tái hiện và dùng số đó ở cả hai nơi; không tạo bộ số riêng cho sơ đồ. Giữ chi tiết kỹ thuật và `file:dòng` trong hồ sơ điều tra. Khi cần nêu tên biến, thuộc tính hoặc hằng số trên sơ đồ để giải thích điều kiện, giữ đúng tên trong code và nói rõ tác dụng bằng tiếng Việt tự nhiên.

**Khi đã xác định được nguyên nhân gốc:**

- Dùng nét đậm cho các mũi tên trên đường dẫn đến lỗi và ghi rõ điều kiện ở chỗ rẽ nhánh. Nếu chỉ xác định từ code, ghi **“Đường xử lý giải thích lỗi theo code”**, không gọi là đường đã chạy.
- Đánh dấu **★ Điểm gây lỗi** tại bước xử lý sai hoặc thiếu kiểm tra. Ghi ngắn code xử lý sai hoặc thiếu kiểm tra gì, và vì sao việc đó dẫn đến kết quả sai ở bước xử lý sau.
- Đánh dấu riêng **⚠ Biểu hiện lỗi**. Nếu điểm gây lỗi và nơi lỗi xuất hiện khác nhau, thể hiện rõ hai vị trí và đường xử lý nối giữa chúng.

**Khi chưa xác định được nguyên nhân gốc:**

- Vẽ đến **bước xử lý cuối cùng đã xác nhận**. Tại chỗ không thể điều tra tiếp, ghi **“Chưa thể điều tra tiếp”**, kèm thông tin còn thiếu và điều cần kiểm tra.
- Nếu đã xác nhận các nhánh trong code nhưng chưa biết lần chạy thực tế đi nhánh nào, có thể vẽ các nhánh đó và ghi **“Chưa xác nhận nhánh đã chạy”** ngay tại ô điều kiện. Không đánh dấu một nhánh là đường đã chạy nếu chưa có bằng chứng.
- Không đánh dấu điểm dừng điều tra là **“Điểm gây lỗi”**. Nếu đã ghi nhận hiện tượng nhưng chưa chứng minh được bước xử lý nào dẫn tới hiện tượng đó, ghi hiện tượng riêng và **không nối bằng mũi tên**.
- Trên sơ đồ chỉ ghi ngắn **thiếu gì và cần kiểm tra gì**. Nêu việc cần hỗ trợ trong phần giải thích; để cách thu thập và vị trí kỹ thuật trong hồ sơ điều tra.

### Điểm dừng

- Nếu chưa xác định được nguyên nhân gốc, dừng ở Bước 3 và ghi Bước 4 là **Chưa thực hiện**.

## Bước 4. Đề xuất, đánh giá và bàn giao phương án để kiểm chứng

### Đầu vào

- Các bước tái hiện và kết quả mong đợi ở Bước 1; nguyên nhân gốc, bằng chứng và mức xác nhận ở Bước 3.

### Điều kiện tiên quyết

- Đã xác định được nguyên nhân gốc ở Bước 3.

### Công việc thực hiện

#### Bước 4.1. Đề xuất phương án

- Nếu có nhiều hướng khả thi với phạm vi ảnh hưởng khác nhau, nêu các phương án cần so sánh. Chỉ đề xuất, không sửa source. Việc đánh giá phương án có đáp ứng yêu cầu và ảnh hưởng đến luồng nào khác thuộc Bước 4.2.
- **Chỉ đề xuất phương án thay đổi logic xử lý:**
  + Nêu rõ logic xử lý nào cần thay đổi và thay đổi như thế nào để sửa lỗi.
  + Không được đề xuất thực hiện luồng thao tác khác để che đậy lỗi.

#### Bước 4.2. Đánh giá phương án

Đánh giá từng phương án đã lập ở Bước 4.1 theo hai nội dung: **có xử lý được nguyên nhân gốc không** và **có thể làm thay đổi hành vi của chức năng UI nào khác không**. Chỉ đối chiếu trên source, **không sửa code hoặc cấu hình**.

Khi có nhiều phương án cần rà soát độc lập, giao **mỗi phương án cho một sub-agent**. Mỗi agent nhận quy trình tái hiện và kết quả mong đợi ở Bước 1, nguyên nhân gốc và bằng chứng ở Bước 3, cùng nội dung Bước 4.1 của phương án được giao. Agent tự đánh giá cả hai nội dung dưới đây, không dựa vào kết luận của phương án khác và không chọn phương án thay main agent.

##### 4.2.1. Đánh giá khả năng xử lý lỗi theo từng bước tái hiện

Dùng **Bước 1 làm chuẩn đối chiếu**, **Bước 3 để xác định cơ chế gây lỗi**, và **Bước 4.1 để biết phương án dự kiến đổi gì**. Kiểm tra luồng dự kiến trên source nhưng không lập bảng hoặc ghi lại toàn bộ kết quả theo từng bước.

- Đi lần lượt qua **từng bước tái hiện gốc**, giữ nguyên số bước và thao tác. Ở bước chạy logic dự kiến sửa, đối chiếu mã thay đổi, điều kiện chạy và nhánh, dữ liệu hoặc trạng thái dự kiến thay đổi.
- Ở bước dùng kết quả từ bước trước, kiểm tra nơi code đọc hoặc sử dụng kết quả đó. Không gán thêm vị trí sửa cho bước chỉ nhận hệ quả. Nếu phương án làm thay đổi thao tác gốc, ghi rõ bước và lý do; không thay thao tác gốc bằng thao tác khác để tránh lỗi.
- Nếu bước chỉ quan sát, đối chiếu **kết quả dự kiến quan sát được** với Bước 1; không tìm event riêng. Nếu chưa nối được thay đổi với kết quả mong đợi, ghi rõ mắt xích còn thiếu và cách xác minh.

##### 4.2.2. Đánh giá ảnh hưởng sang chức năng UI khác

Xuất phát từ **từng mã thay đổi** ở Bước 4.1, không phân loại theo hàm riêng hay hàm common. Tìm các event khác có thể **chạy qua logic bị đổi** hoặc **dùng dữ liệu, trạng thái, kết quả, callback hay cấu hình bị đổi**, kể cả khi chúng không gọi trực tiếp đoạn code dự kiến sửa.

Truy ngược theo thứ tự: **vị trí dự kiến sửa → nơi gọi hoặc nơi sử dụng giá trị bị đổi → handler/event → dòng đăng ký `.tbl` hoặc ánh xạ liên quan → màn hình và thao tác UI**.

#### Bước 4.3. Khuyến nghị và bàn giao để kiểm chứng

- **Khuyến nghị:** Tổng hợp kết quả đánh giá. Không khuyến nghị phương án không xử lý được nguyên nhân gốc. Trong các phương án còn lại, ưu tiên phương án ít làm đổi hành vi ngoài phạm vi lỗi nhất. So sánh dựa trên **chức năng UI có thể bị tác động, điều kiện phát sinh, hậu quả cụ thể và phần còn thiếu bằng chứng**, không dựa vào số dòng sửa hay số lượng tham chiếu. Nếu thiếu bằng chứng ở điểm quyết định, ghi khuyến nghị có điều kiện hoặc chưa đủ cơ sở khuyến nghị. Develop là bên chốt phương án.

### Lưu ý

- **Chỉ đề xuất, không sửa source.**
- **Việc hành vi lỗi đổi thành hành vi đúng không tính là ảnh hưởng ngoài luồng lỗi.**

### Ghi báo cáo

**Ghi vào hồ sơ điều tra (`INVESTIGATION`):**

- Ghi các phương án, thay đổi cụ thể và ảnh hưởng trong hồ sơ điều tra.
- Khuyến nghị và việc cần kiểm chứng.

**Ghi vào báo cáo bàn giao (`REPORT`):**

- Chỉ dẫn liên kết đến các mục của Bước 4 trong hồ sơ điều tra (`INVESTIGATION`), không chép lại nội dung.

#### Cách trình bày chung của Bước 4

- Viết bằng tiếng Việt tự nhiên. Nói rõ **ở đâu, trong điều kiện nào, chương trình làm gì và kết quả ra sao**. Không dùng danh sách tên hàm thay cho lời giải thích.
- **Dùng thuật ngữ quen thuộc với develop.** Không bắt buộc dịch các thuật ngữ như `event`, `handler`, `callback` hoặc `test case` nếu cách gọi tiếng Anh quen dùng trong dự án hoặc bản dịch làm tối nghĩa. Dùng nhất quán một cách gọi trong báo cáo. Nếu mục đích là chỉ cho develop cách thao tác và đối chiếu kết quả, dùng **“Hướng dẫn kiểm tra lại”**. Khi dẫn một test case đã có, giữ nguyên tên hoặc mã của nó, ví dụ `TC05`.
- Giữ đúng tên hàm, biến, ID và chữ hiển thị trên UI. Khi một giá trị quyết định kết quả, giải thích vai trò của nó trong luồng đang xét. Dẫn `file:dòng` trong hồ sơ điều tra.
- Phân biệt **hành vi hiện tại**, **hành vi dự kiến sau khi sửa** và **kết quả đã kiểm tra khi chạy**. Nếu chưa đủ bằng chứng, ghi rõ chưa biết điều gì và cần kiểm tra gì.
- Khi hướng dẫn kiểm tra, viết theo thứ tự develop sẽ thao tác: **mở màn hình → tạo trạng thái ban đầu → thực hiện thao tác → quan sát kết quả cần thấy**. Nếu hướng dẫn đã có ở mục trước, dẫn lại đúng mục thay vì chép lại.

#### Cách trình bày — Phương án đề xuất (Bước 4.1)

- Mở đầu mục **Phương án đề xuất** bằng **Điểm gây lỗi**: dẫn lại bước xử lý ở Bước 3 và nêu logic sai tại đó dẫn đến biểu hiện nào. Chỉ ghi một lần nếu các phương án xử lý cùng một điểm gây lỗi.
- Trình bày từng phương án theo thứ tự: **Cách sửa → Bảng vị trí sửa**.

**Cách sửa:**

- Đặt tên phương án theo thay đổi chính. Có thể dùng mã `PA1`, `PA2` để đối chiếu, nhưng không dùng mã thay cho tên.
- Viết 1–2 câu nêu chương trình đang xử lý thế nào ở điểm gây lỗi, cần đổi sang cách nào và vì sao thay đổi đó xử lý được lỗi. Để tên field, giá trị và vị trí sửa cụ thể trong bảng bên dưới nếu không cần chúng để hiểu cách sửa.

**Bảng vị trí sửa:**

| Mã thay đổi | Vị trí sửa | Nội dung sửa | Tác dụng trực tiếp |
|---|---|---|---|

- **Mỗi vị trí sửa một dòng, một mã.** Sửa ở 5 vị trí thì ghi đủ 5 dòng. Nếu nhiều entry cùng đổi theo một quy tắc, mô tả quy tắc một lần nhưng vẫn ghi riêng từng entry để dẫn lại ở Bước 4.2.
- **Vị trí sửa:** Ghi `file:dòng` và tên hàm, nhánh hoặc ID entry liên quan. Nếu không có số dòng, ghi tên file và dấu mốc đủ để tìm lại, chẳng hạn *trong hàm `onApplyFilter`, trước lời gọi `loadResults()`*. Nếu mới xác minh được một phần, ghi rõ phần đã biết và phần còn thiếu, ví dụ: *Đã xác định hàm `onApplyFilter`; chưa xác định vị trí chèn lệnh trong hàm*. Không suy đoán tên hàm hoặc số dòng.
- **Nội dung sửa:** Dùng đúng tên biến, field, hàm, hằng số hoặc ID trong source. Ghi cụ thể **đổi giá trị nào sang giá trị nào**, **thêm hoặc bỏ điều kiện gì**, hoặc **chuyển lời gọi từ trước sang sau thao tác nào**. Nếu chỉ thay một nhóm bit trong một field, ghi tên field, giá trị cần thay và tên flag phải giữ. Tránh câu chung chung như *“cập nhật trạng thái cho phù hợp”*.
- **Nhiều ý trong cùng một ô:** Mỗi ý bắt đầu bằng dấu gạch ngang, ngăn bằng `<br>` thay cho dấu chấm phẩy. Giữ mỗi hàng bảng trên một dòng Markdown. Nếu biểu thức trong ô có dấu `|`, viết `\|` để không tách nhầm cột.
- **Tác dụng trực tiếp:** Ghi dữ liệu, trạng thái hoặc nhánh xử lý sẽ thay đổi tại vị trí đó. Nếu thay đổi nhằm giữ một hành vi, ghi rõ hành vi nào được giữ và trong điều kiện nào. Không lặp kết quả cuối của cả phương án ở từng dòng.

**Ví dụ giả lập — Chọn cảm biến nhưng vùng chi tiết vẫn hiện dữ liệu cũ**

**Hiện tượng:** Trên **màn hình Trạng thái cảm biến**, vùng **Chi tiết** đang hiển thị dữ liệu của **Cảm biến 1**. (1) Chọn **Cảm biến 2** trong danh sách **Cảm biến**. (2) Quan sát vùng **Chi tiết**, không thao tác thêm. Danh sách đã hiển thị lựa chọn **Cảm biến 2**, nhưng vùng **Chi tiết** vẫn hiển thị dữ liệu của **Cảm biến 1**.

**Điểm gây lỗi:** Handler C++ gọi `sensor_read()` với `activeSensorId` (cảm biến đang hiển thị) thay vì `selectedId` (cảm biến vừa chọn), nên vùng **Chi tiết** vẫn hiện dữ liệu của cảm biến cũ.

**Cách sửa:** Truyền `selectedId` thay cho `activeSensorId` khi gọi `sensor_read()` để vùng **Chi tiết** hiển thị dữ liệu của cảm biến vừa chọn.

| Mã thay đổi | Vị trí sửa | Nội dung sửa | Tác dụng trực tiếp |
|---|---|---|---|
| `PA1-01` | `SensorStatusView.cpp`, trong `onSensorSelected()` | Đổi `sensor_read(activeSensorId, &reading)` thành `sensor_read(selectedId, &reading)`. | `sensor_read()` đọc dữ liệu theo `selectedId`. |

#### Cách trình bày — Đánh giá khả năng xử lý lỗi (Bước 4.2.1)

Dùng kết quả đối chiếu để đánh giá và khuyến nghị phương án, không ghi mục **Kết luận đối chiếu** riêng. Nếu phát hiện phương án không đáp ứng, có hành vi ngoài dự kiến hoặc còn thiếu bằng chứng, ghi điểm vướng ở mục **Khuyến nghị và việc cần kiểm chứng**.

#### Cách trình bày — Ảnh hưởng sang chức năng UI khác (Bước 4.2.2)

Với từng luồng tìm được, ghi rõ:

- **Vì sao và ở đâu có thể bị ảnh hưởng:** Nêu mã thay đổi, đoạn xử lý liên quan (`file:dòng`), màn hình, nút/phím và thao tác. Chỉ rõ event chạy qua logic bị đổi hoặc dùng giá trị bị đổi **trong điều kiện nào**. Nếu điều đó có thể xảy ra trong một trạng thái hợp lệ, vẫn đưa vào đánh giá dù thao tác thông thường không đi qua.
- **Hành vi và hậu quả có thể xảy ra:** Nêu hành vi nào có thể khác trước và điều đó ảnh hưởng thế nào tới thao tác trên MMI hoặc dữ liệu đang xử lý. Ví dụ: hộp thoại có thể tự đóng, làm mất tên file đang nhập. Nếu đã truy được event tới phần thay đổi nhưng chưa biết kết quả quan sát sẽ khác thế nào, ghi **Chưa xác định hậu quả** và nêu phần cần kiểm tra thêm.
- **Căn cứ đánh giá:** Ghi **Có căn cứ từ source** khi đã truy được event và điều kiện khiến nó chạy qua logic bị đổi hoặc dùng giá trị bị đổi. Ghi **Chưa đủ bằng chứng** nếu còn thiếu mắt xích và nêu rõ thiếu gì. Chỉ ghi **Đã loại trừ trong phạm vi đã rà** khi có căn cứ event không thể chạy qua logic bị đổi **và** không phụ thuộc vào giá trị bị đổi. Có căn cứ từ source **không đồng nghĩa với đã quan sát thấy hồi quy khi chạy**.
- **Hướng dẫn kiểm tra lại:** Ghi rõ màn hình cần mở, trạng thái ban đầu, các thao tác theo đúng thứ tự và kết quả cần giữ nguyên. Nếu phải qua màn hình khác hoặc thực hiện thao tác chuẩn bị để tạo đúng trạng thái, ghi đầy đủ các bước đó. Nêu rõ dấu hiệu cho thấy hành vi đã thay đổi ngoài ý muốn.

| Mã thay đổi | Màn hình / thao tác UI / event | Vì sao và trong điều kiện nào (`file:dòng`) | Hành vi có thể đổi và hậu quả | Căn cứ đánh giá | Hướng dẫn kiểm tra lại |
|---|---|---|---|---|---|

**Nếu chưa phát hiện ảnh hưởng sang chức năng khác**, ghi rõ đã rà những event nào và căn cứ vì sao chưa thấy hành vi thay đổi. Nếu còn luồng chưa truy đủ, ghi rõ phần chưa xác nhận.

#### Cách trình bày — Khuyến nghị và việc cần kiểm chứng (Bước 4.3)

- **Kiểm chứng lỗi gốc:** Dẫn lại các bước và tiêu chí mong đợi ở Bước 1; chỉ ghi thêm điều cần kiểm chứng mà Bước 1 chưa nêu.
- **Kiểm tra hồi quy trong cùng chức năng:** Liệt kê các hành vi cần giữ dù không phải là lỗi gốc. Với mỗi hành vi, ghi trạng thái ban đầu, thao tác theo thứ tự và kết quả cần thấy.
- **Kiểm tra hồi quy ở chức năng UI khác:** Dẫn đến hướng dẫn kiểm tra trong bảng ở Bước 4.2.2 của phương án tương ứng. Giữ liên kết với **mã thay đổi, màn hình/thao tác và điều kiện có rủi ro** để develop kiểm tra đúng luồng.
- **Ghi mức kiểm chứng:** Tách rõ nội dung **đã đối chiếu trên source**, **đã kiểm chứng khi chạy** và **còn chờ kiểm tra**. Không kết luận “đã hết lỗi” hoặc “không có hồi quy” nếu chưa chạy trên bản sửa.

### Điểm dừng

- **Bàn giao và dừng:** Trả liên kết đến báo cáo bàn giao và hồ sơ điều tra, nêu các điểm develop cần kiểm chứng và yêu cầu develop chốt phương án. Không tự chốt, không sửa source và không viết báo cáo thiết kế ở lượt điều tra này.
