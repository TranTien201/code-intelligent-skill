# Bước 3. Dùng quy trình tái hiện để xác định event liên quan đến lỗi

## Đầu vào

- Các bước tái hiện đã đánh số ở Bước 1 và các file UI, bảng đăng ký event, file xử lý đã tìm ở Bước 2.

## Điều kiện tiên quyết

- Không còn điểm cần xác nhận ở Bước 2, hoặc develop đã xác nhận hay đồng ý tiếp tục.

## Công việc thực hiện

1. **Phân biệt thao tác và quan sát.** Với mỗi thao tác, ghi màn hình, thành phần UI, thao tác và trạng thái ngay trước đó. Nếu bước chỉ yêu cầu quan sát, không tìm event riêng; dùng kết quả quan sát để đối chiếu với thao tác trước đó.
2. **Tìm event cho từng thao tác theo thứ tự UI → `.tbl` → code xử lý.** Dùng tên hoặc ID của thành phần UI để tìm dòng đăng ký trong file `.tbl`, rồi đọc hàm được đăng ký. Một thao tác có thể đi qua nhiều event; chỉ ghi các event giúp giải thích kết quả. Nếu cùng một nút được thao tác nhiều lần, kiểm tra riêng từng lần vì trạng thái trước thao tác có thể khác.
3. **Đối chiếu code với hiện tượng.** Với mỗi event liên quan, ghi điều kiện quyết định nhánh xử lý và code thực sự làm gì. Nếu hành vi mong đợi không xảy ra, kiểm tra hàm thực hiện hành vi đó **không được gọi**, **được gọi nhưng thoát sớm**, hay **đi theo nhánh khác**. Nếu source chưa đủ để phân biệt, ghi rõ điều gì chưa xác nhận.
4. **Truy tiếp khi handler chưa giải thích đủ hiện tượng.** Khi yêu cầu là xác định nguyên nhân gốc, nếu handler đã tìm được chưa giải thích đầy đủ kết quả quan sát, tiếp tục lần theo phần code thực sự quyết định kết quả, kể cả logic dùng chung ngoài module đang điều tra. Đối chiếu trạng thái trước và sau thao tác, dữ liệu được truyền giữa các hàm và điều kiện chọn nhánh.
5. **Chỉ ra event nào giải thích lỗi và cách kiểm tra lại.** Ghi `file:dòng` cho định nghĩa UI, dòng đăng ký event và đoạn code quyết định kết quả. Phân biệt event tạo trạng thái ban đầu với event trực tiếp giải thích hiện tượng lỗi. Nếu chỉ đọc source, ghi rõ chưa xác nhận bằng chạy thực tế.

## Lưu ý

- Chỉ kết luận nguyên nhân khi bằng chứng giải thích được cả hành vi đã xảy ra và vì sao hành vi mong đợi không xảy ra. Nếu chưa đủ bằng chứng, ghi rõ mắt xích còn thiếu và cách xác minh.

## Ghi báo cáo

**Ghi vào hồ sơ điều tra (`INVESTIGATION`):**

- Hướng dẫn lần theo source.
- Kết luận nguyên nhân gốc.

**Ghi vào báo cáo bàn giao (`REPORT`):**

- Viết một phần giải thích ngắn và một flowchart.

### Cách trình bày hồ sơ điều tra — Hướng dẫn lần theo source

- Mở đầu bằng màn hình, trạng thái và thao tác đã được đánh số. Nêu chỗ develop mới nên mở source trước.
- Viết theo từng câu hỏi cần trả lời, theo thứ tự xử lý: **mở chỗ nào → kiểm tra giá trị hoặc điều kiện gì → xác định được điều gì**. Dẫn `file:dòng` ngay cạnh nhận định nó chứng minh; không gom tên hàm và số dòng thành một danh sách rời.
- Phân biệt **đã xác nhận từ source**, **đã xác nhận khi chạy** và **còn là giả thuyết**. Với giả thuyết, ghi bằng chứng còn thiếu và cách xác minh.

### Cách trình bày hồ sơ điều tra — Kết luận nguyên nhân gốc

- **Vị trí gây lỗi:** Nêu thành phần, cấu hình hoặc nhánh logic gây lỗi, kèm `file:dòng`.
- **Cơ chế gây lỗi:** Giải thích vì sao logic đó tạo ra kết quả thực tế và vì sao kết quả mong đợi không xảy ra. Phân biệt nơi tạo ra lỗi với event trực tiếp bộc lộ lỗi nếu chúng khác nhau.
- **Bằng chứng đối chiếu:** Dẫn về các bước tái hiện hoặc bước xử lý tương ứng trong hồ sơ điều tra, không lặp lại toàn bộ bằng chứng.
- **Mức xác nhận:** Ghi rõ kết luận dựa trên source hay đã được kiểm chứng khi chạy. Nếu chưa đủ bằng chứng, ghi **“Chưa xác định được nguyên nhân gốc”**, kèm mắt xích còn thiếu và cách xác minh.

### Cách trình bày báo cáo bàn giao — Giải thích nguyên nhân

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

### Cách trình bày báo cáo bàn giao — Flowchart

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

## Điểm dừng

- Nếu chưa xác định được nguyên nhân gốc, dừng ở Bước 3 và ghi Bước 4 là **Chưa thực hiện**.
