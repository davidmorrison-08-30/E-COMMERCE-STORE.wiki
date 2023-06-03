## ✨PHÂN TÍCH QUY TRÌNH NGHIỆP VỤ

<details>
<summary>1. Chức năng đăng ký (user)</summary>

- Quy tắc đăng ký tài khoản đã được quy định trong trang [TÀI KHOẢN USER](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/wiki/TÀI-KHOẢN-USER)

- Điền các thông tin cần thiết vào form tạo tài khoản:

  + User nhập username mong muốn của mình, chú ý đến các nguyên tắc đã được đề cập ở trên
  + Tạo một password mạnh, an toàn và đáp ứng các nguyên tắc đã được đề cập ở trên
  + Xác nhận lại password để bảo đảm sự chính xác và tránh lỗi đánh máy
  + Nhập số điện thoại của bạn, mã vùng mặc định là +84

![USER](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/assets/69495668/4aa78b5d-6861-485c-930a-8d79400d054d)

</details>

<details>
<summary>2. Chức năng đăng nhập (user)</summary>

- Sau khi tạo tài khoản thì user có thể đăng nhập vào website. User nhập username và password đã tạo trước đó, hệ thống sẽ kiểm tra thông tin
  vừa nhập có tồn tại trong database hay không
 
- Nếu không thì hệ thống sẽ báo lỗi và yêu cầu user nhập lại username và password

- Nếu có thì chuyển đến trang chủ của user

![USER_2](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/assets/69495668/403061ea-d497-4fe3-9910-19166db92515)

</details>

<details>
<summary>3. Chức năng xem thông tin cá nhân (user)</summary>

- Chức này cho phép khách hàng truy cập vào để xem kiểm tra lại và thực hiện thao tác chỉnh sửa thông tin cá nhân mà mình đã đăng ký để tránh trường hợp bị sai thông tin: số điện thoại, mật khẩu, email, tên người dùng

![Quy trình xem thông tin cá nhân_1](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/assets/126219192/11a518d0-e9b5-456a-9edb-e8bb18b60292)

</details>

<details>
<summary>4. Chức năng tìm kiếm sản phẩm (user)</summary>

- Chức năng này giúp khách hàng tìm kiếm được sản phẩm bằng cách thao tác trên thanh tìm kiếm. Khách hàng gõ tên sản phẩm lên thanh tìm kiếm, hệ thống sẽ lọc ra các kết quả tìm kiếm sản phẩm có tên gần nhất với tên sản phẩm khách hàng đưa ra. Nếu không tìm thấy thì kết quả sẽ hiển thị 'Không tìm thấy'

- Tìm hiểu thêm về thanh [TÌM KIẾM](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/wiki/T%C3%8CM-KI%E1%BA%BEM) tại đây.


![tìm kiếm sp_1png](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/assets/126219192/73162483-91b8-4f52-905b-add298b4a30e)


</details>

<details>
<summary>5. Chức năng xem sản phẩm (user)</summary>

- Sau khi người dùng tìm được sản phẩm mình cần, nhấp chuột trái vào hình sản phẩm sẽ giúp khách hàng tham khảo được thông tin về sản phẩm.

- Các tiêu chí có thể xem bao gồm:
  + [CÁC THÔNG SỐ KĨ THUẬT](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/wiki/C%C3%81C-TH%C3%94NG-S%E1%BB%90-K%E1%BB%B8-THU%E1%BA%ACT). 
  + [HÌNH MINH HỌA CHO SẢN PHẨM](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/wiki/H%C3%8CNH-MINH-H%E1%BB%8CA-CHO-S%E1%BA%A2N-PH%E1%BA%A8M). 
  + [GIÁ CẢ](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/wiki/GI%C3%81-C%E1%BA%A2).
- Khi nhấn vào xem sản phẩm, nếu database báo về hết sản phẩm sẽ thông báo về cho khách hàng:"Sản phẩm đã bán hết." sau đó khách hàng sẽ lựa chọn đợi hàng mới hoặc xem sản phẩm khác

![VIEW](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/blob/%C4%90.Anh-21520569/VIEW.drawio%20(1).png)

</details>

<details>
<summary>6. Chức năng quản lý giỏ hàng (user)</summary>

- Giỏ hàng là "nơi" lưu trữ những sản phẩm đang chờ được đặt mua của khách hàng 

- Khách hàng có thể thêm sản phẩm mình mình thích, thay đổi số lượng hoặc xóa đi những sản phẩm không còn mong muốn nữa

- Đặt mua sản phẩm: 

  + Khách hàng chọn sản phẩm và số lượng muốn mua
  
  + Khách hàng điền các thông tin: họ và tên, địa chỉ giao hàng, số điện thoại vào form thanh toán

  + Phương thức thanh toán mặc định là tiền mặt 

- Sau khi đặt mua sản phẩm, một đơn hàng sẽ được tạo ra. Khách hàng vào trang web "Đơn hàng" để xem chi tiết đơn hàng

![Cart](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/assets/69495668/eb075a22-746f-47af-a5b7-17c5f0cbc11b)

</details>

<details>
<summary>7. Chức năng đánh giá (user)</summary>

- Quy tắc đánh giá bằng số sao được quy định ở trang [HỆ THỐNG ĐÁNH GIÁ BẰNG SỐ SAO](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/wiki/H%E1%BB%86-TH%E1%BB%90NG-%C4%90%C3%81NH-GI%C3%81-B%E1%BA%B0NG-S%E1%BB%90-SAO)

- Hiển thị trên đánh gia sản phẩm bao gồm:

  + Tên người đánh giá được hiển thị là tên đã dùng khi đăng kí thành viên
  + Số sao đánh giá (là số nguyên n, 0<=n<=5)
  + Lý do đưa ra đánh giá (tối thiểu 50 ký tự)
 
- Yêu cầu hệ thống:

  + Sau khi tính trung bình số sao sẽ làm tròn đến hàng phần chục(VD: 4,4/5 sao)

![RATING](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/blob/%C4%90.Anh-21520569/RATING.drawio%20.png)

</details>

<details>
<summary>8. Chức năng quản lý đơn hàng (admin)</summary>

1. Xác nhận đơn hàng:
* Khi khách hàng hoàn tất việc đặt hàng, thông tin đơn hàng sẽ được gửi đến trang quản lý đơn hàng trong hệ thống. 
* Admin sẽ xem qua thông tin đơn hàng và xác nhận tính hợp lệ của đơn hàng, bao gồm kiểm tra:
  * Số lượng sản phẩm
  * Giá cả
  * Mã sản phẩm
  * Thông tin khách hàng
  * Địa chỉ giao hàng 
để đảm bảo rằng đơn hàng được xử lý đúng cách.

2. Xử lý đơn hàng:
* Nếu đơn hàng hợp lệ, admin sẽ phải xử lý đơn hàng. Quá trình này bao gồm: 
  * Kiểm tra số lượng sản phẩm trong kho
  * Phân phối đơn hàng cho các nhân viên vận chuyển
  * Đưa ra quyết định về việc tiếp nhận, từ chối hoặc điều chỉnh đơn hàng
* Nếu trong quá trình xử lý đơn hàng có vấn đề gì xảy ra, admin cần phải giải quyết kịp thời để đảm bảo việc giao hàng cho khách hàng được hoàn thành đúng thời gian và đầy đủ.

3. Thanh toán và giao hàng:
* Sau khi đơn hàng được xác nhận và xử lý, admin sẽ chạy quá trình thanh toán và giao hàng. 
* Trong quá trình này, admin sẽ kiểm tra tính chính xác của hóa đơn thanh toán, đảm bảo rằng khách hàng đã thanh toán đầy đủ số tiền và thông báo cho đội ngũ vận chuyển để giao hàng cho khách hàng. 
* Admin cần phải theo dõi quá trình giao hàng để đảm bảo rằng đơn hàng được giao tới khách hàng đúng thời điểm và đầy đủ nhất có thể.

4. Theo dõi đơn hàng:
* Admin cần theo dõi đơn hàng và cập nhật trạng thái của đơn hàng, bao gồm việc cập nhật khi đơn hàng được xác nhận, xử lý, thanh toán và giao hàng thành công. 
* Khi gặp vấn đề trong quá trình xử lý đơn hàng, admin cần phải giải quyết những vấn đề này kịp thời để đảm bảo rằng đơn hàng được giao tới khách hàng đúng thời điểm và đầy đủ nhất có thể.

5. Quản lý kho:
* Để đảm bảo rằng các sản phẩm được cung cấp cho khách hàng đúng thời điểm, admin cần phải quản lý kho hàng của cửa hàng. 
* Trong quá trình này, admin cần kiểm tra số lượng sản phẩm hiện có trong kho, đưa ra quyết định về việc nhập kho hoặc xuất kho sản phẩm và đảm bảo rằng sản phẩm được lưu trữ và quản lý một cách an toàn và hợp lý.

6. Xử lý khiếu nại hoặc trả hàng:
* Nếu khách hàng có khiếu nại hoặc yêu cầu trả hàng, admin cần phải xử lý các trường hợp này một cách nhanh chóng và hiệu quả để đảm bảo sự hài lòng của khách hàng

7. Thống kê: 
* Để đánh giá hiệu quả hoạt động của cửa hàng và đưa ra các quyết định kinh doanh hợp lý, admin cần thực hiện các báo cáo và thống kê về:
  *  Doanh thu 
  *  Sản phẩm bán chạy 
  *  Số lượng đơn hàng
  *  Chi phí 
  *  Lợi nhuận 
* Dựa trên thông tin này, admin có thể đưa ra các quyết định điều chỉnh hoạt động của cửa hàng để tăng hiệu quả và tối ưu hóa lợi nhuận.

</details>

<details>
<summary>9. Chức năng nhận đơn hàng và giao hàng (admin)</summary>
1. Tiếp nhận đơn hàng:

*   • Khách hàng đặt hàng thông qua website, điện thoại hoặc tới cửa hàng để đặt hàng.
*   • Nhân viên cửa hàng tiếp nhận thông tin đơn hàng của khách hàng, bao gồm sản phẩm, số lượng, giá cả và địa chỉ giao hàng.
*   • Nhân viên kiểm tra thông tin đơn hàng để đảm bảo tính chính xác và đầy đủ của thông tin.
*   • Nếu thông tin đơn hàng chưa đầy đủ hoặc không rõ ràng, nhân viên sẽ liên lạc với khách hàng để xác nhận thêm thông tin.

2. Xử lý đơn hàng:

*   • Nhân viên cửa hàng kiểm tra thông tin đơn hàng và xác nhận số lượng sản phẩm, giá cả và thông tin khách hàng.
*   • Sau khi xác nhận thông tin đơn hàng, nhân viên tạo ra đơn hàng trong hệ thống quản lý đơn hàng của cửa hàng.
*   • Đơn hàng sẽ được đánh số để dễ dàng theo dõi và quản lý.
*   • Hệ thống quản lý đơn hàng sẽ tự động cập nhật số lượng sản phẩm còn lại trong kho của cửa hàng.

3. Lựa chọn sản phẩm:

*   • Nhân viên kho hàng sẽ xác nhận danh sách sản phẩm trong đơn hàng và kiểm tra số lượng sản phẩm còn lại trong kho.
*   • Sau đó, họ sẽ lấy các sản phẩm cần thiết từ kho và chuẩn bị cho việc giao hàng.

4. Giao hàng:

*   • Nhân viên giao hàng sẽ xác nhận thông tin giao hàng, bao gồm tên khách hàng, địa chỉ, số điện thoại liên lạc và thời gian giao hàng.
*   • Họ sẽ lấy sản phẩm từ kho hàng và kiểm tra lại số lượng và tính trạng sản phẩm trước khi đi giao hàng.
*   • Nhân viên đi đến địa chỉ giao hàng của khách hàng theo thời gian đã hẹn và giao hàng.
*   • Nếu khách hàng không có mặt tại địa chỉ giao hàng, nhân viên sẽ liên lạc để xác nhận thông tin hoặc sắp xếp lại thời gian giao hàng.

5. Cập nhật đơn hàng:

*   • Sau khi giao hàng thành công, nhân viên cửa hàng sẽ cập nhật lại đơn hàng trong hệ thống quản lý đơn hàng của cửa hàng với thông tin vận chuyển và trạng thái đơn hàng.
*   • Trạng thái đơn hàng được cập nhật để cho biết đơn hàng đã được giao thành công hoặc có vấn đề trong quá trình giao hàng.

6. Thanh toán:

*   • Hệ thống thanh toán của cửa hàng sẽ tự động tính toán số tiền phải thu từ khách hàng dựa trên thông tin đơn hàng và giao hàng.
*   • Sau đó, nhân viên cửa hàng sẽ thu tiền từ khách hàng và cập nhật lại trạng thái thanh toán trong hệ thống quản lý đơn hàng.

7. Hoàn tất đơn hàng:

*   • Đơn hàng sẽ được đánh dấu là hoàn tất trong hệ thống quản lý đơn hàng của cửa hàng sau khi quá trình giao hàng và thanh toán hoàn thành.
*   • Nếu khách hàng yêu cầu đổi trả sản phẩm, nhân viên sẽ hỗ trợ khách hàng và hướng dẫn thực hiện quy trình đổi trả sản phẩm cho khách hàng.

8. Quản lý kho:

*   • Nhân viên cửa hàng sẽ kiểm tra số lượng sản phẩm còn lại trong kho hàng sau khi đã lấy ra các sản phẩm để chuẩn bị giao hàng.
*   • Nếu kho hàng không đủ số lượng sản phẩm để phục vụ khách hàng, nhân viên sẽ thông báo cho người quản lý để lập kế hoạch nhập hàng mới.
*   • Các sản phẩm mới sẽ được nhập vào kho hàng và cập nhật trong hệ thống quản lý đơn hàng để tiếp tục phục vụ khách hàng một cách tốt nhất.

9. Quản lý đơn hàng:
*   • Hệ thống quản lý đơn hàng sẽ giúp nhân viên cập nhật và theo dõi trạng thái của đơn hàng một cách nhanh chóng và hiệu quả.
*   • Điều này giúp cho nhân viên có thể xử lý các vấn đề liên quan đến đơn hàng và giải quyết các khó khăn một cách nhanh chóng và chính xác.
![image](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/assets/105165586/9aab3623-1ba6-4a84-813b-80c052a9e447)

</details>

<details>
<summary>10. Chức năng quản lý sản phẩm (admin)</summary>
1. Nhập sản phẩm vào hệ thống:

* Nhân viên quản lý sản phẩm tiếp nhận thông tin sản phẩm từ nhà cung cấp hoặc kiểm tra các đơn đặt hàng của khách hàng để xác định sản phẩm cần nhập.
* Thông tin sản phẩm bao gồm: tên sản phẩm, mã sản phẩm, giá bán, số lượng, mô tả, hình ảnh và danh mục.
* Nhân viên nhập thông tin sản phẩm vào hệ thống và gắn thẻ sản phẩm để dễ dàng quản lý trong kho.

2. Quản lí kho hàng:

* Nhân viên quản lý kho hàng sẽ kiểm tra số lượng sản phẩm trong kho hàng và cập nhật số liệu vào hệ thống.
* Nếu số lượng sản phẩm còn ít, nhân viên quản lý kho hàng sẽ đặt hàng với nhà cung cấp để đảm bảo đủ hàng cho khách hàng.

3. Cập nhật giá bán sản phẩm:

* Các sản phẩm có giá bán thay đổi theo thời gian và nhân viên quản lí sản phẩm phải luôn cập nhật giá bán mới nhất.
* Khi có chính sách giảm giá, nhân viên quản lí sản phẩm sẽ cập nhật giá bán theo chính sách đó.

4. Xử lí hàng hóa không còn sử dụng được:

* Khi sản phẩm cũ hoặc hỏng hóc, nhân viên quản lý sản phẩm sẽ xác định số lượng sản phẩm và loại bỏ chúng khỏi danh sách sản phẩm trong hệ thống.
* Nếu sản phẩm còn bảo hành, nhân viên sẽ thực hiện các thủ tục bảo hành để đổi hoặc sửa chữa sản phẩm.

5. Quản lí doanh số sản phẩm:

* Nhân viên quản lý sản phẩm sẽ theo dõi số lượng sản phẩm bán ra và tính toán doanh số theo từng sản phẩm hoặc danh mục sản phẩm.
* Dựa vào số liệu doanh số, nhân viên quản lý sản phẩm sẽ thực hiện phân tích, đánh giá và điều chỉnh chiến lược bán hàng để tăng doanh số sản phẩm.

6. Tổng kết và báo cáo:

* Cuối mỗi kỳ tính toán (thường là một tháng), nhân viên quản lý sản phẩm sẽ tổng kết số liệu sản phẩm nhập, số liệu sản phẩm bán ra, số lượng sản phẩm tồn kho và doanh số.
* Nhân viên quản lý sản phẩm sẽ lập báo cáo và gửi cho quản lý cửa hàng để họ có thể đánh giá hiệu quả của chiến lược kinh doanh và đưa ra các điều chỉnh cần thiết.

![image](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/assets/105165586/b0110493-4fae-413e-8536-b1fea8644e65)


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