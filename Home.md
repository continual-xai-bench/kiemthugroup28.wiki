# I. Các thành viên của nhóm
* Nguyễn Thành Đạt
*
*
*
*
# II. Giới thiệu về kỹ thuật Inspection
   Inspection là một trong những loại kỹ thuật review được dùng phổ biến nhất trong dự án phần mềm. Mục đích của Inspection là làm các thành viên họp có sự đồng thuật cao về công việc đã làm được và phê chuẩn cho sử dụng trong dự án. Sản phẩm thường được inspection thường là tài liệu yêu cầu kỹ thuật của phầm mềm và kế hoạch test. Trong một inspection, một sản phẩm (code hoặc tài liệu yêu cầu) đã làm sẽ được chọn để đánh giá và một team họp để đánh giá sản phẩm đó.
   Trong một cuộc họp inspection, người điều hành sẽ dẫn dắt team đi từ trang này sang trang khác của sản phẩm. **Mục đính của buổi họp inspection là xác định và sửa chung các defect**. Người điều hành không thực sự đọc sản phẩm ra thành tiếng mà cung cấp thời gian team thời gian để đọc. Các thành viên của team phải tiến hành đọc sản phẩm trước khi tham gia vào cuộc họp inspection (trong thời gian chuẩn bị). Khi người điều hành đi qua từng trang sẽ hỏi mọi người defects trong trang đó, khi thực hiện xong defects hoặc không có defects sẽ được chuyển sang trang tiếp theo. Trước mỗi buổi họp, các thành viên trong team sẽ được phát một checklist để giúp họ xác định các defects. Checklist này là khác nhau đối với mỗi lại sản phẩm.
# III. Quy trình thực hiện Inspection
## 1. Lên kế hoạch
    Được thực hiện bởi người điều hành. Trong quy trình này người điều hành phải xác định vấn đề, thời gian, địa điểm, sản phẩm, team nào sẽ tham gia vào buổi họp inspection , quá trình diễn ra gồm những phần gì?
## 2. Tổng quan
    Tác giả của sản phẩm sẽ mô tả sản phẩm của mình. Ngoài ra, người điều hành xác nhận rằng mỗi thành viên trong nhóm đã đọc bản photo về sản phẩm, nếu có một người chưa đọc có thể buổi họp sẽ bị hủy.
## 3. Chuẩn bị
    Mỗi thành viên sẽ có một bản in sản phẩm trước buổi họp. Mỗi người sẽ tìm các defect và đánh dấu để đưa ra trong cuộc họp. Trong nhiều tổ chức, người điều hành yêu cầu mỗi thành viên phải gửi một danh sách các defect đã tìm thấy. Tất cả defect sẽ được gộp lại thành một bản ghi duy nhất và đưa tới toàn team. Bước này có thể làm giảm thời gian của cuộc họp bởi vì thay bằng tới toàn bộ sản phẩm đã làm ra qua từng trang, người điều hành chỉ tới bản ghi và tác giả của sản phẩm và thành viên để có thời gian giải quyết defects.
## 4. Họp inspection
    Người điều hành chuyển đến trang đầu của sản phẩm và hỏi có ai tìm ra vấn đề của trang này hay không.  Nếu thành viên nào phát hiện ra vấn đề mà đã tìm thấy trong quá trình chuẩn bị sẽ nêu ra xem vấn để ở đâu, đối với mỗi vấn đề người điều hành sẽ thảo luận với team và tác giả của sản phẩm để giải quyết vấn đề đó. Sau đó mọi người viết chèn vào bản photo sản phẩm của mỗi người để sửa các defect. Người điều hành sẽ bổ sung những thay đổi vào bản ghi. Nếu team không thể sửa được defect đó ngay hoặc cuộc thảo luận kéo dài quá 5 phút thì người điều hành sẽ đánh dấu nó bản ghi như một vấn đề mở và gán nó cho thành viên nào đã nêu ra vấn đề đó để họ có thể làm việc với tác giả. Khi tất cả các vấn đề đã được thảo luận xong thì chuyển sang trang tiếp, quá trình cứ tiếp diễn như vậy cho đến hết.
## 5. Làm lại việc
    Sau khi họp đánh giá kết thúc, tác giả của sản phẩm đã làm ra phải thay đổi trong log kiểm tra và công việc với thành viên của team kiểm tra để giải quyết các vấn đề được mở. khi thay đổi hoàn tất, tác giả sẽ cập nhật sản phẩm đã làm ra qua cho người điều hành.
## 6. Follow-up
    Người điều hành khiển đưa sản phẩm đã cập nhật ra để team kiểm tra. Mỗi thành viên của team sẽ thẩm định nó mà anh ấy có thể phê duyệt sản phẩm. Nếu bất kỳ vấn đề nào chưa được sửa hoặc defects bổ sung mà không được bắt, anh ấy thông báo tới người điều khiển, người kêu gọi 1 buổi họp thanh tra và bắt đầu quá trình inspection lại.
## 7. Phê duyệt
    Nếu bất kì thành viên thanh tra nào cảm thấy rằng vẫn còn có những vấn đề về sản phẩm, một buổi thẩm tra có thể được tổ chức. Tuy nhiên quản lý dự án  và tác giả cũng có thể làm việc các nhân với bất kỳ ai liên quan để chắc là thay đổi phù hợp. khi mỗi thành viên của team cảm thấy thay đổi như  vậy là phù hợp, học có thể phê duyệt cập nhật sản phẩm mà không cần một buổi kiểm tra. Người điều hành bổ sung một trang chữ ký tới sản phẩmvà để một phiên bản chính đã được in. Các sản phẩm đã ký được lưu trữ.
