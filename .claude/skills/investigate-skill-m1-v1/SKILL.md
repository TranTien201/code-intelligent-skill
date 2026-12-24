---
name: investigate-ui-event-handling
description: Điều tra lỗi trong code xử lý event khi người dùng thao tác trên UI; dùng tài liệu khách hàng để khoanh vùng file và xác định nhánh xử lý liên quan mà không sửa code.
---
# Điều tra lỗi trong code xử lý event khi thao tác trên UI

**Quy trình: UI → `.tbl` → code xử lý event.** Khi người dùng thao tác trên UI, dùng tên hoặc ID của nút để tìm mục tương ứng trong file `.tbl`. Mục này cho biết hàm nào được đăng ký xử lý event; đọc code của hàm để xác định nhánh thực sự chạy và đang gặp vấn đề.

## Đầu vào

- **File yêu cầu của khách hàng:** Đường dẫn đến file mô tả vấn đề hoặc nội dung gốc được cung cấp trực tiếp. Đọc cả tài liệu đính kèm được chỉ định nếu có thông tin bổ sung về màn hình, môi trường hoặc thao tác.
- **Source dùng để điều tra:** Đường dẫn source đang có vấn đề và dùng để điều tra. Các source sử dụng chính cho việc điều tra gồm home/, home1/, home2/

## Phạm vi điều tra

- Phân tích yêu cầu, trích xuất thông tin dùng để tìm kiếm, khoanh vùng file và xác định event cùng nhánh xử lý liên quan đến lỗi.
- Dùng màn hình và thành phần UI làm điểm xuất phát để tìm bảng đăng ký event và code xử lý; không điều tra bố cục hay giao diện của UI.
- Dừng ở mức người dùng yêu cầu; không sửa source.

## 1. Phân tích yêu cầu và trích xuất thông tin

Đọc tài liệu gốc và dùng định dạng sau. Giữ nguyên tên màn hình, nhãn, phím và chuỗi lỗi để bước 2 có thể tìm đúng từ khóa. Nếu tài liệu không nêu một thông tin, ghi `Không nêu`; nếu phải suy luận, đánh dấu `Suy luận`.

### Hiện tượng

- **Thông tin nhận diện:** Mã yêu cầu, máy/thiết bị, sản phẩm/module, phiên bản.
- **Vị trí:** Màn hình hoặc hộp thoại, thành phần UI, nhãn hiển thị hoặc phím liên quan.
- **Biểu hiện lỗi:** Thao tác làm lỗi xuất hiện, kết quả thực tế (kèm nguyên văn thông báo nếu có) và kết quả mong đợi.

### Quy trình tái hiện

Ghi điều kiện phát sinh và trạng thái ban đầu, rồi lập bảng theo đúng thứ tự thao tác:

| Bước           | Màn hình và thành phần UI    | Trạng thái trước | Thao tác hoặc phím | Kết quả thực tế | Kết quả mong đợi       |
| ---------------- | --------------------------------- | -------------------- | --------------------- | ------------------- | -------------------------- |
| `<số bước>` | `<tên và nhãn nguyên văn>` | `<trạng thái>`   | `<thao tác>`       | `<quan sát>`     | `<kết quả mong đợi>` |

**Giải thích các cột:**

- **Màn hình và thành phần UI:** màn hình chứa thành phần được thao tác, và thành phần đó (nút, ô nhập, phím), giữ nguyên nhãn.
- **Trạng thái trước:** màn hình nào đang mở và thành phần đang ở trạng thái nào (ví dụ Up hoặc Down) ngay trước thao tác.
- **Thao tác hoặc phím:** thao tác hoặc phím được dùng ở bước này.
- **Kết quả thực tế:** điều quan sát được. Giữ nguyên văn thông báo nếu có.
- **Kết quả mong đợi:** hành vi đúng của bước đó.

**Cách ghi giá trị:** không để trống ô nào. Mỗi ô là một trong các dạng sau:

- **Giá trị nguyên văn:** tài liệu có nêu.
- **`Không nêu`:** tài liệu không nói.
- **`Suy luận: <lý do ngắn>`:** giá trị suy ra từ tài liệu, kể cả giá trị mặc định (ví dụ trạng thái ban đầu mặc định là nút Up).
- **`Bình thường`:** dùng cho kết quả mong đợi của bước chạy đúng, không lỗi.

Nếu mục tái hiện dẫn chiếu sang mục hiện tượng, lấy các bước từ mục đó. Nếu tài liệu không có đủ bước, ghi rõ; mọi bước dựng lại phải được đánh dấu `Suy luận`. Giữ số bước để đối chiếu khi tìm event.

### Ghi chú trong tài liệu

Ghi riêng các thông tin bổ sung được nêu: cách tránh, cách khôi phục, ảnh hoặc log đính kèm, giới hạn ảnh hưởng, tham chiếu báo cáo, phím hoặc đường thao tác khác. Không đưa đường thao tác khác vào quy trình chính nếu chưa có căn cứ cho thấy chúng tương đương. Nếu không có ghi chú, ghi `Không nêu`.

### Kết quả đầu ra của bước 1
- **Bảng bước tái hiện:** bảng theo định dạng trên, gồm các bước từ 1 đến n.
- **Ghi chú trong tài liệu:** tách riêng các thông tin bổ sung, không đưa vào bảng bước tái hiện. Nếu không có ghi chú, ghi `Không nêu`.


## 2. Tìm các file liên quan đến từng bước tái hiện

**Mục đích:** với mỗi bước tái hiện, trả lời: thao tác này dùng những màn hình và nút nào, và từ đó `.tbl` nào, hàm xử lý nào được gọi.

Bước này chưa tìm nguyên nhân lỗi. Phần đó làm ở Bước 3.

### 2.1. Liệt kê những gì cần tìm từ Bước 1

**Thông tin chung của yêu cầu** (lấy từ Hiện tượng và Ghi chú trong tài liệu):

- **Thông tin nhận diện:** tên máy/thiết bị, sản phẩm/module, phiên bản. Dùng để thu hẹp thư mục và file. Mã yêu cầu chỉ để ghi nhận, không dùng làm từ khóa tìm file.
- **Ghi chú trong tài liệu:** tên khác của màn hình, thông tin môi trường. Dùng để thu hẹp phạm vi hoặc thử thêm từ khóa. Không thay thế thao tác chính.

**Với mỗi bước tái hiện, ghi lại:**

- **Màn hình:** tên hoặc tiêu đề màn hình.
- **Thành phần được thao tác hoặc quan sát:** nút, ô nhập, phím, kèm nhãn nguyên văn.
- **Màn hình đích:** màn hình hiện ra sau thao tác, nếu tài liệu có nêu.

Kết quả là bảng `bước → {màn hình, thành phần, màn hình đích nếu có}`. Bảng này dùng để đối chiếu ở các bước sau, chưa phải kết luận.

### 2.2. Tìm file ứng viên

Kết quả của hai bước dưới đây chỉ là **ứng viên**. Một file có thể chỉ trùng từ khóa, hoặc trùng nhãn ở màn hình khác. Việc giữ hay loại làm ở 2.3.

**Dùng từ khóa nào để tìm gì:**

| Từ khóa (lấy từ 2.1) | Dùng để tìm | Ở đâu |
|---|---|---|
| Tên máy, module, phiên bản | Thu hẹp thư mục và file | Bước a |
| Tên màn hình, tiêu đề, tên khác của màn hình (từ ghi chú) | File định nghĩa màn hình | Bước a, b |
| Nhãn nguyên văn của nút, ô nhập, phím | Dòng định nghĩa thành phần, ID của thành phần | Bước b |

**a. Khoanh thư mục.** Dùng `rg --files` hoặc glob để xem tên file và thư mục trong tất cả thư mục source đã cung cấp. Lọc theo tên máy, module hoặc tên màn hình. Không đoán trước thư mục nào chứa code, tài nguyên hay cấu hình, phải kiểm tra rồi mới chọn.

**b. Tìm UI.** Bắt đầu từ từ khóa cụ thể nhất (nhãn nguyên văn, tên màn hình).

- Dùng `rg -l -F` để lọc file theo chuỗi nguyên văn.
- Dùng `rg -n -F` để lấy dòng khớp.
- Dùng `-g` để giới hạn theo loại file thực tế.
- Dùng `-C 3` để đọc vài dòng xung quanh khi cần nối nhãn với tên hoặc ID của thành phần.
- Khi đã có ID thành phần hoặc ID màn hình, dùng chính ID đó cho các lần tìm sau.
- Nếu không tìm thấy nhãn, thử tài nguyên ngôn ngữ khác, tên module, ID viết bằng ký tự ASCII, hoặc kiểm tra mã hóa của file ứng viên.
- Nếu máy không có `rg`, dùng `grep` tương đương.

### 2.3. Xác nhận ứng viên nào thật sự liên quan, theo từng bước

Với mỗi ứng viên, so với bước tái hiện đang xét:

- Có đúng màn hình trong bước đó không?
- Có đúng thành phần được thao tác không?
- Nếu bước có màn hình đích, ứng viên có dẫn tới màn hình đó không?

Rồi xếp vào một trong ba nhóm:

- **Giữ:** chỉ ra được file nằm ở đâu trong chuỗi UI → `.tbl` → hàm xử lý.
- **Loại khỏi bước này:** chỉ trùng từ khóa, không khớp màn hình hoặc thành phần của bước. File này vẫn có thể thuộc bước khác.
- **Chưa xác nhận:** chưa đủ bằng chứng để giữ hoặc loại.

### 2.4. Từ UI đã giữ, tìm `.tbl` và hàm xử lý

1. **Tìm dòng `.tbl`** bằng cặp *màn hình cha + thành phần được thao tác*. Không dùng riêng nhãn hay ID nút, vì chúng có thể trùng giữa các màn hình.
2. **Tìm hàm xử lý:** từ dòng `.tbl`, lấy tên hàm ở `eventFunc` và tìm định nghĩa của hàm đó.
3. **Kiểm tra màn hình đích** (khi bước có màn hình đích): đối chiếu với `childId` trong dòng `.tbl` hoặc lời gọi mở màn hình trong hàm xử lý. Nếu đích được gán bên trong hàm xử lý, chỉ đọc đoạn quyết định đích để xác nhận.

### 2.5. Kết quả của bước 2

Bảng cho từng bước:

| Bước | UI đã giữ (`file:dòng`) | `.tbl` (`file:dòng`) | Hàm xử lý (`file:dòng`) | Trạng thái |
|---|---|---|---|---|

- Trạng thái là **Giữ** hoặc **Chưa xác nhận**.
- Kèm danh sách file đã loại và lý do loại.

### Điểm dừng

Dừng khi mỗi bước đã có chuỗi UI → `.tbl` → hàm xử lý, hoặc đã ghi rõ chỗ nào chưa xác nhận. **Không đọc thân hàm để tìm nguyên nhân ở bước này.** Việc đó thuộc Bước 3.

### Nguyên tắc

- Xác định UI liên quan bằng từ khóa trích từ tài liệu và các bước tái hiện, không dựa vào việc biết trước màn hình hay phím nào.
- Mỗi kết luận về một file phải gắn với một bước tái hiện và một bằng chứng `file:dòng`.
- Thiếu bằng chứng thì ghi "chưa xác nhận", không điền theo đoán.

## 3. Chạy từng bước tái hiện trên source để tìm nguyên nhân gốc

**Mục đích:** chạy từng dòng của bảng bước tái hiện (Bước 1) trên source bằng cách đọc code, ra kết quả của từng bước, rồi dùng kết quả đó cho bước sau. Từ đó xác định nguyên nhân gốc. Chỉ đọc source, không sửa.

**Đầu vào:**

- **Bảng bước tái hiện (Bước 1): đây là luồng chính.** Thứ tự chạy, thao tác, trạng thái trước, kết quả thực tế và kết quả mong đợi đều lấy từ bảng này.
- **Bảng kết quả 2.5: chỉ để tra cứu.** Với mỗi bước, bảng này cho biết màn hình, thành phần và hàm xử lý được mô tả bằng lời ở Bước 1 nằm ở `file:dòng` nào, để không phải tìm lại.
- Ghi chú trong tài liệu.

**Quy tắc dùng bảng 2.5:**

- Chạy theo từng dòng của bảng Bước 1. Bảng 2.5 **không thay đổi** thứ tự hay nội dung của các bước.
- Với mỗi bước, tra bảng 2.5 theo số bước để lấy `file:dòng` của UI, `.tbl` và hàm xử lý, rồi **mở thẳng tới đó**. Không tìm lại bằng từ khóa.
- **Mục "Chưa xác nhận" ở 2.5:** xử lý trước khi chạy bước đó. Xác định thiếu gì (dòng `.tbl` hay hàm xử lý), bổ sung tối thiểu theo cách ở 2.4. Nếu vẫn không xác nhận được, ghi rõ bước đó chạy trên giả định, không đoán.
- **File đã loại ở 2.5:** không đọc lại, trừ khi lúc truy vết gặp một lời gọi dẫn thẳng tới chính file đó. Khi đó ghi lý do cho việc đưa file vào.
- **Chỉ được tìm thêm file** trong hai trường hợp, và luôn dùng tên chính xác: hàm hoặc giá trị mới gặp khi truy vết mà 2.5 chưa có, hoặc mục "Chưa xác nhận" cần bổ sung.

### 3.1. Lập bảng trạng thái

Lập một bảng trạng thái, cập nhật sau mỗi bước và mang từ bước này sang bước sau:

| Mục trạng thái | Giá trị hiện tại | Ghi ở đâu (bước, `file:dòng`) |
|---|---|---|

- Mục trạng thái gồm giá trị biến, cờ, cấu hình, màn hình đang mở, trạng thái nút. Chỉ ghi những mục mà code đọc hoặc ghi trong lúc truy vết.
- Trạng thái ban đầu lấy từ cột "Trạng thái trước" của bước 1 trong bảng Bước 1 và từ code khởi tạo hoặc giá trị mặc định. Giá trị không xác định được thì ghi `Giả định`, và kiểm tra kết quả có phụ thuộc vào giá trị đó không.
- Nếu trạng thái theo code khác cột "Trạng thái trước" của tài liệu, lấy code làm chuẩn và ghi lại sự khác biệt.

### 3.2. Chạy từng bước

Làm lần lượt từng dòng của bảng Bước 1, từ bước 1 đến hết. **Không bỏ bước.** Xong các mục của bước này mới sang bước sau.

**a. Đầu vào của bước:**

- Lấy từ dòng của bước trong bảng Bước 1: thao tác hoặc phím, kết quả thực tế, kết quả mong đợi.
- Tra bảng 2.5 theo số bước để lấy `file:dòng` của UI, `.tbl` và hàm xử lý.
- Từ bước 2 trở đi, trạng thái trước lấy từ bảng trạng thái, không lấy lại từ tài liệu.

**b. Truy vết**, tùy loại bước:

- **Bước quan sát:** không tìm event riêng. Dùng bảng trạng thái đối chiếu với kết quả thực tế của tài liệu.
- **Bước điều hướng** (chỉ để tới màn hình cần thiết): chỉ ghi vào bảng những thay đổi về màn hình, cửa sổ, giá trị. Nếu bước sau cần một giá trị mà bước này đã ghi, quay lại đọc sâu bước này.
- **Bước thao tác:**
  1. **Liệt kê tất cả event** mà thao tác kích hoạt (nhấn, nhả, đóng, cập nhật…). Đọc dòng `.tbl` đã tra từ 2.5 để lấy mọi event gắn với nó, không chỉ `eventFunc`. Chỉ đọc framework thêm khi framework gọi thêm event ngoài dòng `.tbl`.
  2. **Đọc từng hàm xử lý.** Với mỗi điều kiện, ghi giá trị thật của các biến trong điều kiện và nhánh nào chạy.
  3. **Truy ngược.** Với mỗi giá trị trong điều kiện, tìm nơi nó được ghi lần cuối (bước trước, code khởi tạo, hoặc cấu hình `.tbl`), rồi ghi vào bảng. Tìm bằng tên chính xác của biến hoặc giá trị đó.
  4. **Đi sâu vào hàm được gọi** khi một trong ba điều đúng:
     - hàm ghi giá trị mà một điều kiện sau đọc,
     - hàm quyết định việc mở, đóng hoặc cập nhật đúng thứ đang quan sát,
     - kết quả hàm trả về được dùng trong một điều kiện.

     Ngược lại, tóm một dòng rồi đi tiếp. Hàm chung và framework nằm ngoài module vẫn phải đọc nếu thuộc ba trường hợp trên. Nếu hàm đã có trong bảng 2.5, mở theo `file:dòng` đã ghi. Nếu chưa có, tìm định nghĩa bằng tên hàm chính xác (`rg -n -F "<tên hàm>"`), không tìm bằng mô tả hành vi. Mỗi file mới gặp ngoài 2.5 ghi vào bảng file bổ sung ở phần Đầu ra.
  5. **Đọc ý nghĩa của thuộc tính cấu hình** (loại màn hình, cờ, kiểu cửa sổ) trong code của framework. Không đoán theo tên.
  6. **Cùng một nút bấm nhiều lần:** xét riêng từng lần, với trạng thái trước của từng lần.

**c. Kết quả theo code:** sau bước này code đã làm gì (giá trị nào đổi, màn hình nào mở hoặc đóng, nút ở trạng thái nào). Cập nhật bảng trạng thái.

**d. Đối chiếu với bảng Bước 1:**

- Kết quả theo code **khớp** "Kết quả thực tế": sang bước sau.
- **Không khớp** "Kết quả thực tế": truy vết chưa đủ, đọc tiếp trước khi sang bước sau. Nếu đọc hết mà vẫn không khớp, ghi "chưa giải thích được" kèm phần chưa đọc được rồi sang bước sau.
- Kết quả theo code **khác** "Kết quả mong đợi": đánh dấu đây là bước lỗi, và chỉ ra thuộc trường hợp nào: hàm không được gọi, được gọi nhưng thoát sớm, hay đi theo nhánh khác.

**e. Bằng chứng:** ghi `file:dòng` cho từng mắt xích ở trên. Phần đã có ở 2.5 thì dùng lại `file:dòng` đó.

**Quay lại:** nếu ở bước sau phát hiện nguyên nhân nằm ở bước trước, quay lại sửa phần của bước trước và bảng trạng thái. Không viết một phần phân tích riêng bên ngoài.

### 3.3. Xác định nguyên nhân

1. **Bước lỗi** là bước đầu tiên mà kết quả theo code khác "Kết quả mong đợi". Bước lỗi chưa chắc là bước chứa nguyên nhân khởi đầu, vì có bước cho kết quả đúng nhưng để lại trạng thái xấu.
2. **Truy ngược từ điều kiện làm sai nhánh:** giá trị hoặc trạng thái sai được ghi ở đâu. Hỏi "vì sao giá trị hoặc trạng thái này sai" liên tục cho tới khi gặp một đoạn code hoặc một giá trị cấu hình cụ thể.
3. **Tách thành ba phần**, mỗi phần kèm bằng chứng:
   - **Nguyên nhân khởi đầu:** bước nào, thay đổi hoặc cấu hình nào làm trạng thái sai lần đầu, kể cả thời điểm trạng thái bắt đầu sai.
   - **Cơ chế phát sinh:** chuỗi từ nguyên nhân khởi đầu đến hiện tượng.
   - **Hậu quả về sau:** những bước chỉ chịu hậu quả do trạng thái sai kéo dài. Không nhầm với nguyên nhân.
4. **Kiểm tra nguyên nhân.** Nguyên nhân chỉ được chấp nhận khi giải thích được cả bốn điều sau:
   - kết quả thực tế của mọi bước, kể cả các bước sau bước lỗi đầu tiên,
   - vì sao cách tránh có tác dụng (nó loại bỏ điều kiện nào),
   - vì sao cách khôi phục có tác dụng,
   - điều kiện phát sinh nêu trong tài liệu.

   Thiếu một điều thì nguyên nhân chưa xong, quay lại 3.2.
5. Nếu chỉ tìm được một lỗi nằm giữa chuỗi mà chưa chứng minh nó là nguyên nhân khởi đầu, ghi rõ điều đó. Không gọi nó là nguyên nhân gốc.

### 3.4. Mức chắc chắn

Với mỗi mắt xích trong chuỗi nguyên nhân, ghi một trong hai:

- **Đã xác nhận từ source:** có `file:dòng` hỗ trợ trực tiếp.
- **Giả thuyết:** ghi rõ cần kiểm chứng thêm điều gì.

Không viết giả thuyết như kết luận. Bằng chứng phải nối thành chuỗi từ thao tác đến hiện tượng, không chỉ liệt kê các đoạn code liên quan. Nếu có nhiều nhánh có thể phát sinh lỗi, nêu rõ nhánh nào đã xác nhận, nhánh nào chỉ là khả năng.

### 3.5. Tự kiểm trước khi sang Bước 4

- Mọi dòng của bảng Bước 1 đã được chạy đủ các mục chưa, có bước nào bỏ qua không?
- Mỗi bước đã tra bảng 2.5 và mở đúng `file:dòng`, hay vẫn tìm lại từ đầu?
- Mọi file ngoài 2.5 đã được ghi vào bảng file bổ sung kèm lý do chưa?
- Các mục "Chưa xác nhận" của 2.5 đã được bổ sung hoặc ghi rõ là giả định chưa?
- Mọi điều kiện quyết định nhánh đã có giá trị thật và nơi giá trị được ghi chưa?
- Nguyên nhân đã giải thích được mọi bước, cách tránh, cách khôi phục chưa?
- Mắt xích nào còn là giả thuyết, đã ghi rõ chưa?

### Đầu ra Bước 3

- **Bảng event theo từng bước:** bước, thao tác và kết quả đối chiếu lấy từ bảng Bước 1. Cột gồm: bước | thao tác hoặc quan sát | UI → `.tbl` → event (`file:dòng` tra từ 2.5) | điều kiện và kết quả trong code | kết quả theo code so với tài liệu | bằng chứng `file:dòng`.
- **Bảng file bổ sung:** bước | `file:dòng` | vì sao phải đọc (các file mới phát sinh trong lúc truy vết, không có ở 2.5).
- **Bảng trạng thái cuối cùng.**
- **Nguyên nhân:** nguyên nhân khởi đầu, cơ chế phát sinh, hậu quả về sau.
- **Mức chắc chắn và bằng chứng** cho từng mắt xích.

Chỉ sang Bước 4 khi nguyên nhân khởi đầu đã được xác nhận.

## 4. Đề xuất giải pháp

**Mục đích:** từ nguyên nhân đã xác định ở Bước 3 và thông tin ở Bước 1, đưa ra hướng giải quyết cho người dùng: giải pháp nào, giải quyết được vấn đề gì, vì sao chọn. Sau đó kiểm tra lại giải pháp bằng chính bảng bước tái hiện.

**Lưu ý:** đây là **đề xuất**. Không sửa file trong source của người dùng và không tạo bản sao đã sửa. Thay đổi đề xuất chỉ được ghi trong báo cáo dưới dạng mô tả và đoạn code đề xuất, kèm `file:dòng` của chỗ cần sửa.

**Đầu vào:** nguyên nhân từ Bước 3 (chuỗi nguyên nhân, mức chắc chắn, bảng trạng thái), bảng bước tái hiện và ghi chú trong tài liệu ở Bước 1.

**Điều kiện vào:** nguyên nhân khởi đầu ở Bước 3 đã được xác nhận từ source. Nếu còn là giả thuyết, **không đưa giải pháp chốt**. Chỉ nêu hướng có điều kiện, đánh dấu rõ cần xác nhận gì trước.

### 4.1. Xác định mục tiêu

- Hành vi đúng cần đạt: lấy từ cột "Kết quả mong đợi" ở bảng Bước 1.
- Mắt xích nào trong chuỗi nguyên nhân (nguyên nhân khởi đầu, cơ chế phát sinh, hậu quả) cần được cắt.
- Mức ảnh hưởng nêu trong tài liệu (ví dụ chỉ ảnh hưởng hiển thị) để cân nhắc mức can thiệp.

### 4.2. Đưa ra phương án

Với mỗi phương án, ghi:

- **Mô tả:** sửa gì.
- **Cắt mắt xích nào:** mỗi thay đổi phải chỉ rõ nó cắt mắt xích nào của chuỗi nguyên nhân. Đây là phần giải thích vì sao giải pháp xử lý được vấn đề.
- **Thay đổi đề xuất:** từng chỗ cần xóa, sửa hoặc thêm. Mỗi chỗ ghi file, dòng, nội dung hiện tại và nội dung đề xuất.
- **Phạm vi:** mọi vị trí khác có cùng mẫu cần đổi theo (tìm bằng tên hoặc giá trị chính xác), kèm giá trị cụ thể.
- **Loại giải pháp:** sửa nguyên nhân khởi đầu, giảm nhẹ, hoặc tạm thời. Giải pháp chỉ che triệu chứng phải ghi rõ, không trình bày như sửa gốc.

Nếu chỉ có một hướng hợp lý, nói rõ lý do, không thêm phương án cho đủ số.

**Giải pháp tạm thời:** cách tránh và cách khôi phục trong tài liệu (nếu có) ghi riêng, tách khỏi giải pháp sửa nguyên nhân.

### 4.3. Kiểm tra từng phương án

Mỗi phương án phải qua ba kiểm tra:

1. **Chạy lại bảng Bước 1** với thay đổi đề xuất, theo cách giả lập như Bước 3. Ghi bảng so sánh:

   | Bước | Kết quả mong đợi | Kết quả theo code (hiện tại) | Kết quả theo code (sau sửa) | Đạt |
   |---|---|---|---|---|

   Mọi bước phải đạt.
2. **Kiểm tra nơi khác:** tìm mọi chỗ dùng chung đoạn code hoặc cấu hình sẽ sửa, và xác nhận chúng vẫn đúng.
3. **Đối chiếu tài liệu:** giải pháp phải phù hợp với cách tránh, cách khôi phục và điều kiện phát sinh.

### 4.4. Chọn phương án và giải thích

- Phương án được chọn và vì sao: sửa đúng nguyên nhân khởi đầu, phạm vi nhỏ, ít rủi ro, đạt cả ba kiểm tra.
- Vì sao loại các phương án còn lại.
- Giải pháp xử lý được vấn đề gì: nêu mắt xích nào được cắt và hiện tượng nào hết.

### 4.5. Phần chưa kiểm chứng

Các kiểm tra trên là giả lập bằng cách đọc source, chưa chạy thật. Ghi rõ điều đó, kèm danh sách bước tái hiện người dùng nên chạy lại trên máy thật sau khi áp dụng.

### 4.6. Tự kiểm trước khi trả kết quả

- Nguyên nhân khởi đầu đã xác nhận trước khi đề xuất chưa?
- Mỗi thay đổi đã chỉ rõ cắt mắt xích nào chưa?
- Mỗi phương án đã đủ chỗ sửa và phạm vi cùng mẫu chưa?
- Đã chạy lại toàn bộ bảng Bước 1 và kiểm tra nơi khác chưa?
- Đã ghi rõ là đề xuất, không sửa file, và là kiểm tra bằng đọc source chưa?

### Đầu ra Bước 4

- **Bảng phương án:** phương án | thay đổi đề xuất (`file:dòng`, hiện tại → đề xuất) | mắt xích bị cắt | loại giải pháp | phạm vi | chọn hoặc loại, kèm lý do.
- **Bảng so sánh trước và sau sửa** cho phương án được chọn (từ 4.3).
- **Giải pháp tạm thời** (nếu có) và **phần chưa kiểm chứng** cùng danh sách bước nên chạy lại.

## 5. Trả kết quả

- **Hiện tượng:** màn hình, thao tác, thực tế so với mong đợi.
- **Quy trình tái hiện:** điều kiện ban đầu và các bước đánh số.
- **Ghi chú trong tài liệu:** cách tránh, cách khôi phục và các thông tin bổ sung nếu có.
- **File liên quan:** bảng `vai trò | file:dòng | bằng chứng`, tối thiểu UI, binding và handler nếu truy được.
- **Event theo từng bước tái hiện:** dùng bảng đầu ra ở Bước 3.
- **Kết luận:** event trực tiếp giải thích triệu chứng; event liên quan nhưng không trực tiếp gây triệu chứng; phần chưa xác minh. Nêu rõ kết luận dựa trên source hay chạy thực tế.
