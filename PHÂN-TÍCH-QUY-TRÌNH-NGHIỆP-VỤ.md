## ✨PHÂN TÍCH QUY TRÌNH NGHIỆP VỤ

<details>
<summary>1. Chức năng đăng ký</summary>

- Quy tắc đăng ký tài khoản đã được quy định trong trang [TÀI KHOẢN USER](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/wiki/TÀI-KHOẢN-USER)

- Điền các thông tin cần thiết vào form tạo tài khoản:

  + User nhập username mong muốn của mình, chú ý đến các nguyên tắc đã được đề cập ở trên
  + Tạo một password mạnh, an toàn và đáp ứng các nguyên tắc đã được đề cập ở trên
  + Xác nhận lại password để bảo đảm sự chính xác và tránh lỗi đánh máy
  + Nhập số điện thoại của bạn, mã vùng mặc định là +84

![USER](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/assets/69495668/4aa78b5d-6861-485c-930a-8d79400d054d)

</details>

<details>
<summary>2. Chức năng đăng nhập</summary>

- Sau khi tạo tài khoản thì user có thể đăng nhập vào website. User nhập username và password đã tạo trước đó, hệ thống sẽ kiểm tra thông tin
  vừa nhập có tồn tại trong database hay không
 
- Nếu không thì hệ thống sẽ báo lỗi và yêu cầu user nhập lại username và password

- Nếu có thì chuyển đến trang chủ của user

![USER_2](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/assets/69495668/403061ea-d497-4fe3-9910-19166db92515)

</details>

<details>
<summary>3. Chức năng xem thông tin cá nhân</summary>

- Chức này cho phép khách hàng truy cập vào để xem kiểm tra lại và thực hiện thao tác chỉnh sửa thông tin cá nhân mà mình đã đăng ký để tránh trường hợp bị sai thông tin: địa chỉ nhà, họ tên, số điện thoại... 

![Quy trình xem thông tin cá nhân_1](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/assets/126219192/11a518d0-e9b5-456a-9edb-e8bb18b60292)

</details>

<details>
<summary>4. Chức năng tìm kiếm sản phẩm</summary>

- Chức năng này giúp khách hàng tìm kiếm được sản phẩm bằng cách thao tác trên thanh tìm kiếm. Khách hàng gõ tên sản phẩm lên thanh tìm kiếm, hệ thống sẽ lọc ra các kết quả tìm kiếm sản phẩm có tên gần nhất với tên sản phẩm khách hàng đưa ra. Nếu không tìm thấy thì kết quả sẽ hiển thị 'Không tìm thấy'

![tìm kiếm sp_1png](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/assets/126219192/73162483-91b8-4f52-905b-add298b4a30e)


</details>

<details>
<summary>5. Chức năng xem sản phẩm</summary>

- Sau khi người dùng tìm được sản phẩm mình cần, nhấp chuột trái vào hình sản phẩm sẽ giúp khách hàng tham khảo được thông tin về sản phẩm.

- Các tiêu chí có thể xem bao gồm:
  + [CÁC THÔNG SỐ KĨ THUẬT](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/wiki/C%C3%81C-TH%C3%94NG-S%E1%BB%90-K%E1%BB%B8-THU%E1%BA%ACT). 
  + [HÌNH MINH HỌA CHO SẢN PHẨM](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/wiki/H%C3%8CNH-MINH-H%E1%BB%8CA-CHO-S%E1%BA%A2N-PH%E1%BA%A8M). 
  + [GIÁ CẢ](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/wiki/GI%C3%81-C%E1%BA%A2).
- Khi nhấn vào xem sản phẩm, nếu database báo về hết sản phẩm sẽ thông báo về cho khách hàng:"Sản phẩm đã bán hết." sau đó khách hàng sẽ lựa chọn đợi hàng mới hoặc xem sản phẩm khác

![VIEW](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/blob/%C4%90.Anh-21520569/VIEW.drawio.png)

</details>

<details>
<summary>6. Chức năng quản lý giỏ hàng</summary>
</details>

<details>
<summary>7. Chức năng đánh giá</summary>

- Quy tắc đánh giá bằng số sao được quy định ở trang [HỆ THỐNG ĐÁNH GIÁ BẰNG SỐ SAO](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/wiki/H%E1%BB%86-TH%E1%BB%90NG-%C4%90%C3%81NH-GI%C3%81-B%E1%BA%B0NG-S%E1%BB%90-SAO)

- Hiển thị trên đánh gia sản phẩm bao gồm:

  + Tên người đánh giá được hiển thị là tên đã dùng khi đăng kí thành viên
  + Số sao đánh giá (là số nguyên n, 0<=n<=5)
  + Lý do đưa ra đánh giá (tối thiểu 50 ký tự)
 
- Yêu cầu hệ thống:

  + Lọc ra những đánh giá spam, không trực quan( những đánh giá không liên quan, những đánh giá dùng ngôn từ nhạy cảm, những đánh giá có số sao không tương ứng với nhận xét)
  + Sau khi tính trung bình số sao sẽ làm tròn đến hàng phần chục(VD: 4,4/5 sao)

![RATING](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/blob/%C4%90.Anh-21520569/RATING.drawio.png)

</details>

<details>
<summary>8. Chức năng quản lý đơn hàng</summary>
</details>

<details>
<summary>9. Chức năng nhận đơn hàng và giao hàng</summary>
</details>

<details>
<summary>10. Chức năng quản lý sản phẩm</summary>
</details>

<details>
<summary>a. Khách hàng</summary>

- Duyệt sản phẩm theo các cách:

	+ Duyệt theo kết quả tìm kiếm

	+ Duyệt theo từng loại sản phẩm

	+ Duyệt ở ngay trang chủ của website

- Xem những thuộc tính của một sản phẩm như: hình minh họa, giá cả, các thông số kỹ thuật, đánh giá

- So sánh hai sản phẩm thuộc cùng 1 loại với nhau dựa trên các thuộc tính của chúng

- Thêm sản phẩm muốn mua vào giỏ hàng, xóa sản phẩm khỏi giỏ hàng

- Thực hiện thanh toán giỏ hàng với các bước:

	+ Điền họ tên

	+ Điền số điện thoại

	+ Điền địa chỉ giao hàng

	+ Chọn hình thức thanh toán: Internet Banking hoặc trả tiền mặt

- Sau khi mua một món hàng xong, khách hàng có thể cho số sao đánh giá và feedback

- Khách hàng có thể liên hệ tổng đài của cửa hàng hoặc gửi mail để nhờ hỗ trợ hoặc giải đáp thắc mắc về đơn hàng, bảo hành hoặc 
chất lượng sản phẩm. Mỗi mục đích sẽ có một số điện thoại riêng


</details>

<details>
<summary>b. Administrator</summary>

- Quản lý các mặt hàng:

	+ Tải các mặt hàng mới lên website

	+ Loại bỏ những mặt hàng không còn bán nữa

	+ Cập nhật hàng tồn kho lên hệ thống quản lý cửa hàng

- Quản lý các đơn đặt hàng:

	+ Tiếp nhận những đơn đặt hàng mới

	+ Các trạng thái của đơn: Pending và Delivered. Pending: đang được xử lý bởi administrator và chưa được gia. Delivered: đã được giao

- Tiếp nhận và phản hồi các feedback, đánh giá và thắc mắc của khách hàng

- Quản lý khách hàng:
  
        + Xem thông tin khách hàng

        + Thực hiện những thay đổi trong thông tin của khách hàng

        + Xem lịch sử mua hàng của khách hàng

- Chịu trách nhiệm cho nội dung và cách thiết kế website

- Quy định cách đặt tài khoản và mật khẩu cho khách hàng và nhân viên

- Thống kê về tình hình kinh doanh của cửa hàng theo định kỳ (tháng, quý, năm)

- Kiểm soát hoạt động ra vào website của người dùng nhằm ngăn chặn website không bị tấn công DDoS

</details>