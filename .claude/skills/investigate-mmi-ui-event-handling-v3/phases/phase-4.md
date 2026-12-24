# Bước 4. Đề xuất, đánh giá và bàn giao phương án để kiểm chứng

## Đầu vào

- Các bước tái hiện và kết quả mong đợi ở Bước 1; nguyên nhân gốc, bằng chứng và mức xác nhận ở Bước 3.

## Điều kiện tiên quyết

- Đã xác định được nguyên nhân gốc ở Bước 3.

## Công việc thực hiện

### Bước 4.1. Đề xuất phương án

- Nếu có nhiều hướng khả thi với phạm vi ảnh hưởng khác nhau, nêu các phương án cần so sánh. Chỉ đề xuất, không sửa source. Việc đánh giá phương án có đáp ứng yêu cầu và ảnh hưởng đến luồng nào khác thuộc Bước 4.2.
- **Chỉ đề xuất phương án thay đổi logic xử lý:**
  + Nêu rõ logic xử lý nào cần thay đổi và thay đổi như thế nào để sửa lỗi.
  + Không được đề xuất thực hiện luồng thao tác khác để che đậy lỗi.

### Bước 4.2. Đánh giá phương án

Đánh giá từng phương án đã lập ở Bước 4.1 theo hai nội dung: **có xử lý được nguyên nhân gốc không** và **có thể làm thay đổi hành vi của chức năng UI nào khác không**. Chỉ đối chiếu trên source, **không sửa code hoặc cấu hình**.

Khi có nhiều phương án cần rà soát độc lập, giao **mỗi phương án cho một sub-agent**. Mỗi agent nhận quy trình tái hiện và kết quả mong đợi ở Bước 1, nguyên nhân gốc và bằng chứng ở Bước 3, cùng nội dung Bước 4.1 của phương án được giao. Agent tự đánh giá cả hai nội dung dưới đây, không dựa vào kết luận của phương án khác và không chọn phương án thay main agent.

#### 4.2.1. Đánh giá khả năng xử lý lỗi theo từng bước tái hiện

Dùng **Bước 1 làm chuẩn đối chiếu**, **Bước 3 để xác định cơ chế gây lỗi**, và **Bước 4.1 để biết phương án dự kiến đổi gì**. Kiểm tra luồng dự kiến trên source nhưng không lập bảng hoặc ghi lại toàn bộ kết quả theo từng bước.

- Đi lần lượt qua **từng bước tái hiện gốc**, giữ nguyên số bước và thao tác. Ở bước chạy logic dự kiến sửa, đối chiếu mã thay đổi, điều kiện chạy và nhánh, dữ liệu hoặc trạng thái dự kiến thay đổi.
- Ở bước dùng kết quả từ bước trước, kiểm tra nơi code đọc hoặc sử dụng kết quả đó. Không gán thêm vị trí sửa cho bước chỉ nhận hệ quả. Nếu phương án làm thay đổi thao tác gốc, ghi rõ bước và lý do; không thay thao tác gốc bằng thao tác khác để tránh lỗi.
- Nếu bước chỉ quan sát, đối chiếu **kết quả dự kiến quan sát được** với Bước 1; không tìm event riêng. Nếu chưa nối được thay đổi với kết quả mong đợi, ghi rõ mắt xích còn thiếu và cách xác minh.

#### 4.2.2. Đánh giá ảnh hưởng sang chức năng UI khác

Xuất phát từ **từng mã thay đổi** ở Bước 4.1, không phân loại theo hàm riêng hay hàm common. Tìm các event khác có thể **chạy qua logic bị đổi** hoặc **dùng dữ liệu, trạng thái, kết quả, callback hay cấu hình bị đổi**, kể cả khi chúng không gọi trực tiếp đoạn code dự kiến sửa.

Truy ngược theo thứ tự: **vị trí dự kiến sửa → nơi gọi hoặc nơi sử dụng giá trị bị đổi → handler/event → dòng đăng ký `.tbl` hoặc ánh xạ liên quan → màn hình và thao tác UI**.

### Bước 4.3. Khuyến nghị và bàn giao để kiểm chứng

- **Khuyến nghị:** Tổng hợp kết quả đánh giá. Không khuyến nghị phương án không xử lý được nguyên nhân gốc. Trong các phương án còn lại, ưu tiên phương án ít làm đổi hành vi ngoài phạm vi lỗi nhất. So sánh dựa trên **chức năng UI có thể bị tác động, điều kiện phát sinh, hậu quả cụ thể và phần còn thiếu bằng chứng**, không dựa vào số dòng sửa hay số lượng tham chiếu. Nếu thiếu bằng chứng ở điểm quyết định, ghi khuyến nghị có điều kiện hoặc chưa đủ cơ sở khuyến nghị. Develop là bên chốt phương án.

## Lưu ý

- **Chỉ đề xuất, không sửa source.**
- **Việc hành vi lỗi đổi thành hành vi đúng không tính là ảnh hưởng ngoài luồng lỗi.**

## Ghi báo cáo

**Ghi vào hồ sơ điều tra (`INVESTIGATION`):**

- Ghi các phương án, thay đổi cụ thể và ảnh hưởng trong hồ sơ điều tra.
- Khuyến nghị và việc cần kiểm chứng.

**Ghi vào báo cáo bàn giao (`REPORT`):**

- Chỉ dẫn liên kết đến các mục của Bước 4 trong hồ sơ điều tra (`INVESTIGATION`), không chép lại nội dung.

### Cách trình bày chung của Bước 4

- Viết bằng tiếng Việt tự nhiên. Nói rõ **ở đâu, trong điều kiện nào, chương trình làm gì và kết quả ra sao**. Không dùng danh sách tên hàm thay cho lời giải thích.
- **Dùng thuật ngữ quen thuộc với develop.** Không bắt buộc dịch các thuật ngữ như `event`, `handler`, `callback` hoặc `test case` nếu cách gọi tiếng Anh quen dùng trong dự án hoặc bản dịch làm tối nghĩa. Dùng nhất quán một cách gọi trong báo cáo. Nếu mục đích là chỉ cho develop cách thao tác và đối chiếu kết quả, dùng **“Hướng dẫn kiểm tra lại”**. Khi dẫn một test case đã có, giữ nguyên tên hoặc mã của nó, ví dụ `TC05`.
- Giữ đúng tên hàm, biến, ID và chữ hiển thị trên UI. Khi một giá trị quyết định kết quả, giải thích vai trò của nó trong luồng đang xét. Dẫn `file:dòng` trong hồ sơ điều tra.
- Phân biệt **hành vi hiện tại**, **hành vi dự kiến sau khi sửa** và **kết quả đã kiểm tra khi chạy**. Nếu chưa đủ bằng chứng, ghi rõ chưa biết điều gì và cần kiểm tra gì.
- Khi hướng dẫn kiểm tra, viết theo thứ tự develop sẽ thao tác: **mở màn hình → tạo trạng thái ban đầu → thực hiện thao tác → quan sát kết quả cần thấy**. Nếu hướng dẫn đã có ở mục trước, dẫn lại đúng mục thay vì chép lại.

### Cách trình bày — Phương án đề xuất (Bước 4.1)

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

### Cách trình bày — Đánh giá khả năng xử lý lỗi (Bước 4.2.1)

Dùng kết quả đối chiếu để đánh giá và khuyến nghị phương án, không ghi mục **Kết luận đối chiếu** riêng. Nếu phát hiện phương án không đáp ứng, có hành vi ngoài dự kiến hoặc còn thiếu bằng chứng, ghi điểm vướng ở mục **Khuyến nghị và việc cần kiểm chứng**.

### Cách trình bày — Ảnh hưởng sang chức năng UI khác (Bước 4.2.2)

Với từng luồng tìm được, ghi rõ:

- **Vì sao và ở đâu có thể bị ảnh hưởng:** Nêu mã thay đổi, đoạn xử lý liên quan (`file:dòng`), màn hình, nút/phím và thao tác. Chỉ rõ event chạy qua logic bị đổi hoặc dùng giá trị bị đổi **trong điều kiện nào**. Nếu điều đó có thể xảy ra trong một trạng thái hợp lệ, vẫn đưa vào đánh giá dù thao tác thông thường không đi qua.
- **Hành vi và hậu quả có thể xảy ra:** Nêu hành vi nào có thể khác trước và điều đó ảnh hưởng thế nào tới thao tác trên MMI hoặc dữ liệu đang xử lý. Ví dụ: hộp thoại có thể tự đóng, làm mất tên file đang nhập. Nếu đã truy được event tới phần thay đổi nhưng chưa biết kết quả quan sát sẽ khác thế nào, ghi **Chưa xác định hậu quả** và nêu phần cần kiểm tra thêm.
- **Căn cứ đánh giá:** Ghi **Có căn cứ từ source** khi đã truy được event và điều kiện khiến nó chạy qua logic bị đổi hoặc dùng giá trị bị đổi. Ghi **Chưa đủ bằng chứng** nếu còn thiếu mắt xích và nêu rõ thiếu gì. Chỉ ghi **Đã loại trừ trong phạm vi đã rà** khi có căn cứ event không thể chạy qua logic bị đổi **và** không phụ thuộc vào giá trị bị đổi. Có căn cứ từ source **không đồng nghĩa với đã quan sát thấy hồi quy khi chạy**.
- **Hướng dẫn kiểm tra lại:** Ghi rõ màn hình cần mở, trạng thái ban đầu, các thao tác theo đúng thứ tự và kết quả cần giữ nguyên. Nếu phải qua màn hình khác hoặc thực hiện thao tác chuẩn bị để tạo đúng trạng thái, ghi đầy đủ các bước đó. Nêu rõ dấu hiệu cho thấy hành vi đã thay đổi ngoài ý muốn.

| Mã thay đổi | Màn hình / thao tác UI / event | Vì sao và trong điều kiện nào (`file:dòng`) | Hành vi có thể đổi và hậu quả | Căn cứ đánh giá | Hướng dẫn kiểm tra lại |
|---|---|---|---|---|---|

**Nếu chưa phát hiện ảnh hưởng sang chức năng khác**, ghi rõ đã rà những event nào và căn cứ vì sao chưa thấy hành vi thay đổi. Nếu còn luồng chưa truy đủ, ghi rõ phần chưa xác nhận.

### Cách trình bày — Khuyến nghị và việc cần kiểm chứng (Bước 4.3)

- **Kiểm chứng lỗi gốc:** Dẫn lại các bước và tiêu chí mong đợi ở Bước 1; chỉ ghi thêm điều cần kiểm chứng mà Bước 1 chưa nêu.
- **Kiểm tra hồi quy trong cùng chức năng:** Liệt kê các hành vi cần giữ dù không phải là lỗi gốc. Với mỗi hành vi, ghi trạng thái ban đầu, thao tác theo thứ tự và kết quả cần thấy.
- **Kiểm tra hồi quy ở chức năng UI khác:** Dẫn đến hướng dẫn kiểm tra trong bảng ở Bước 4.2.2 của phương án tương ứng. Giữ liên kết với **mã thay đổi, màn hình/thao tác và điều kiện có rủi ro** để develop kiểm tra đúng luồng.
- **Ghi mức kiểm chứng:** Tách rõ nội dung **đã đối chiếu trên source**, **đã kiểm chứng khi chạy** và **còn chờ kiểm tra**. Không kết luận “đã hết lỗi” hoặc “không có hồi quy” nếu chưa chạy trên bản sửa.

## Điểm dừng

- **Bàn giao và dừng:** Trả liên kết đến báo cáo bàn giao và hồ sơ điều tra, nêu các điểm develop cần kiểm chứng và yêu cầu develop chốt phương án. Không tự chốt, không sửa source và không viết báo cáo thiết kế ở lượt điều tra này.
