****_**`**Bài tuần 9: Tìm hiểu về kĩ thuật xét duyệt code Inspection (thanh kiểm tra mã nguồn)**`**_****

**I.	Giới thiệu về kĩ thuật Inspection:**

   Inspection là một trong những loại kỹ thuật review được dùng phổ biến nhất trong dự án phần mềm. Mục đích của Inspection là làm cho các thành viên có sự đồng thuận cao về công việc đã làm được và phê chuẩn trong dự án. Sản phẩm thường được inspection là tài liệu yêu cầu kỹ thuật của phần mềm và kế hoạch test. Trong một inspection, một sản phẩm (code) đã làm sẽ được chọn để đánh giá và một team họp để đánh giá sản phẩm đó.

   Inspection là qui trình kiểm thử thủ công (chỉ dùng sức người – đọc và kiểm tra code, không dùng máy tính) được gọi là kiểm thử tĩnh, qui trình này có 1 số tính chất sau: 

* Rất hữu hiệu trong việc tìm lỗi nên mỗi project phần mềm nên ta thường dùng kỹ thuật này trong việc kiểm thử phần mềm.
* Dùng trong khoảng thời gian từ lúc phần mềm được viết đến khi phần mềm có thể được kiểm thử bằng máy tính.
* Không có nhiều kết quả toán học đánh giá về các kỹ thuật kiểm thử tĩnh vì chúng chỉ liên quan đến con người.
* Các lỗi được phát hiện càng sớm càng giúp giảm chi phí sửa lỗi và càng giúp nâng cao xác xuất sữa lỗi đúng đắn.
* Lập trình viên dễ dàng chuẩn bị tinh thần khi các kỹ thuật kiểm thử bằng máy tính bắt đầu.

Phương pháp này có thể phát hiện từ 30% - 70% các lỗi viết mã nguồn và lỗi thiết kế logic của phần mềm. Tuy nhiên phương pháp này không hiệu quả trong việc phát hiện các lỗi thiết kế cao cấp như lỗi do hoạt động phân tích yêu cầu phần mềm. Do đó 2 phương pháp kiểm thử tĩnh này chỉ bổ trợ thêm cho các kỹ thuật kiểm thử chính qui bằng máy tính.

**II.	Phương pháp Inspection:**

Bao gồm các thủ tục và các kỹ thuật phát hiện lỗi bởi 1 nhóm người cùng đọc mã nguồn. Các vấn đề liên quan đến phương pháp Inspection là các thủ tục vận hành, các form kết quả cần tạo ra.
Nhóm thanh kiểm tra mã nguồn gồm có 4 người: 

* Người điều hành (chủ tịch hội đồng), thường là kỹ sư QC (Quality Control).
* Lập trình viên phần mềm cần kiểm thử.
* Kỹ sư thiết kế phần mềm (nếu không phải là lập trình viên phần mềm này).
* Chuyên gia kiểm thử.

_1. Yêu cầu:_

a. Người điều hành :

* Nên là người lập trình kinh nghiệm, uy tín.
* Không nên là tác giả phần mềm cần kiểm thử và không cần biết chi tiết về phần mềm cần kiểm thử.
b. Các nhiệm vụ :

* Phân phối các tài liệu cho các thành viên khác trước khi cuộc họp diễn ra. Lập lịch cho buổi họp thanh kiểm tra.
* Điều khiển cuộc họp thanh kiểm tra.
* Ghi nhận các lỗi phát hiện được bởi các thành viên.

_2. Công việc cần chuẩn bị:_

Thời gian và địa điểm buổi họp : Được chọn một cách hợp lý tránh bị gián đoạn.

Thời lượng tối ưu cho mỗi buổi họp là từ 90 tới 120 phút.

Mỗi thành viên cần chuẩn bị thái độ khách quan,có tinh thần xây dựng trong buổi họp.

Các tài liệu cần có cho mỗi thành viên (đã phân phát trước khi cuộc họp diễn ra) :

* Mã nguồn phần mềm cần kiểm thử.
* Danh sách các lỗi quá khứ thường gặp (checklist).

_3. Các hoạt động:_

a. Thảo luận :

Người lập trình sẽ giới thiệu tuần tự từng hàng lệnh cùng luận lý của phần mềm cho các thành viên khác nghe.
Trong khi thảo luận, các thành viên khác đưa ra các câu hỏi và theo dõi phần trả lời để xác định có lỗi ở hàng lệnh nào không ? (Tốt nhất là người lập trình, chứ không phải thành viên khác) sẽ phát hiện được nhiều lỗi trong phần giới thiệu mã nguồn này).

b. Phân tích và kiểm tra :

Các thành viên cùng phân tích phần mềm dựa trên danh sách các lỗi lập trình thường gặp trong quá khứ.
Sau cuộc họp thanh kiểm tra mã nguồn :

* Người điều hành sẽ giao cho người lập trình phần mềm 1 danh sách chứa các lỗi mà nhóm đã tìm được.
* Nếu số lỗi là nhiều hay lỗi phát hiện đòi hỏi sự hiệu chỉnh lớn, người điều hành sẽ sắp xếp 1 buổi thanh kiểm tra khác sau khi phần mềm đã được sửa lỗi.

Chú ý : Các lỗi phát hiện được cũng sẽ được phân tích, phân loại và được dùng để tinh chỉnh lại danh sách các lỗi quá khứ để cải tiến độ hiệu quả cho các lần thanh kiểm tra sau này.

**III.	Checklist:**

Trong một cuộc họp inspection, người điều hành sẽ dẫn dắt team đi từ trang này sang trang khác của sản phẩm. Mục đích của buổi họp inspection là xác định và sửa chung các defect. Người điều hành không thực sự đọc sản phẩm ra thành tiếng mà cung cấp thời gian team thời gian để đọc. Các thành viên của team phải tiến hành đọc sản phẩm trước khi tham gia vào cuộc họp inspection (trong thời gian chuẩn bị). Khi người điều hành đi qua từng trang sẽ hỏi mọi người defects trong trang đó, khi thực hiện xong defects hoặc không có defects sẽ được chuyển sang trang tiếp theo. Trước mỗi buổi họp, các thành viên trong team sẽ được phát một checklist để giúp họ xác định các defects. Checklist này là khác nhau đối với mỗi lại sản phẩm.

Checklist liệt kê các lỗi mà người lập trình thường phạm phải. Đây là kết quả của lịch sử thanh kiểm tra nguồn bởi nhiều người, và ta có thể bỏ bớt/thêm mới các lỗi nếu thấy cần thiết. Các lỗi mà người lập trình thường phạm phải được phân loại thành các nhóm chính :

1. Các lỗi truy xuất dữ liệu (Data Reference Errors)
2. Các lỗi định nghĩa/khai báo dữ liệu (Data-Declaration Errors)
3. Các lỗi tính toán (Computation Errors)
4. Các lỗi so sánh (Comparison Errors)
5. Các lỗi luồng điều khiển (Control-Flow Errors)
6. Các lỗi giao tiếp (Interface Errors)
7. Các lỗi nhập/xuất (Input/Output Errors)
8. Các lỗi khác (Other Checks)



