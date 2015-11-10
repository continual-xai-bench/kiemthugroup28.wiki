
# I. Giới thiệu về Inspection (Thanh tra)
   Thanh tra là hoạt động có tính hình thức nhất của việc khảo sát mã nguồn (review). Việc này có tổ chức cao và đòi hỏi người tham gia phải được đào tạo bài bản. Mục đích của việc thanh tra là giúp người viết cải tiến sản phẩm và cẩn thận hơn trong việc viết chương trình, loại bỏ những lỗi tiềm ẩn sớm nhất có thể, cải thiện chất lượng sản phẩm, những thông tin không gồm trong báo cáo hình thức cũng được truyền tải đến những người trong team như ( tiến độ sự án, kế hoạch kiểm thử)
Thanh tra khác với phản biện chéo( Technical review) và thông qua(walkthrough) ở chỗ: người trình bày mã nguồn không phải là người viết mã nguồn. Điều này đòi hỏi người trình bày phải đọc và hiểu được tư liệu cần trình bày và sẽ cho ý kiến khách quan và thể hiện khác trong cuộc họp thanh tra. Những người khác được gọi là thanh tra viên. Nhiệm vụ của mỗi thanh tra viên là phản biện mã nguồn từ các khía cạnh và góc độ khác nhau: người kiểm thử, người bảo trì, người dùng. Điều này giúp việc đưa ra các quan điểm khác nhau về sản phẩm ra phản biện và thường xác định được các lỗi khác nhau của sản phẩm.
 
Trong buổi họp thanh tra, cần có 1 thanh tra viên duyệt mã nguồn từ đầu đến cuối (để đảm bảo mã nguồn được duyệt đầy đủ), một điều hành viên, một thư ký để đảm bảo các quy tắc được tuân thủ và buổi họp thanh ra được tiến hành hiệu quả.

Sau buổi họp thanh tra, các thanh tra viên tổng kết thành 1 bản báo cáo các lỗi đã được xác định và điều cần làm để khác phục lỗi.

Thanh tra chứng tỏ là một kỹ thuật phát hiện lỗi hiệu quả trong các sản phẩm phần mềm. Kỹ thuật này đang được sử dụng phổ biến.

# II. Quy trình thực hiện Inspection
## 1. Lên kế hoạch
Người điều hành có nhiệm vụ sắp xếp thời gian, địa điểm và thông báo buổi họp. Bên cạnh đó, điều phối viên xác định những vấn đề khác: vai trò và nhiệm vụ của các thành viên tham gia buổi họp, những phần nào sẽ được kiểm tra, phương pháp tiếp cận.
## 2. Tổng quan
Tác giả của sản phẩm sẽ mô tả tổng quan về sản phẩm của mình. 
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

   