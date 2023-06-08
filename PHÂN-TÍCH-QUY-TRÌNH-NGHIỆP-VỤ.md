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
- User nhấn vào để xem sản phẩm, nhập tên sản phẩm mới để tìm kiếm sản phẩm khác 

![VIEW](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/blob/%C4%90.Anh-21520569/VIEW.drawio.png)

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

  + Tên người đánh giá được hiển thị là username
  + Số sao đánh giá (là số nguyên n, 0<=n<=5)
  + Lý do đưa ra đánh giá (tối thiểu 50 ký tự)
 
- Yêu cầu hệ thống:

  + Sau khi tính trung bình số sao sẽ làm tròn đến hàng phần chục(VD: 4,4/5 sao)

![RATING](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/blob/%C4%90.Anh-21520569/RATING.drawio%20.png)

</details>

<details>
<summary>8. Chức năng quản lý đơn hàng (admin)</summary>

1. Xác nhận đơn hàng:
* Khi khách hàng hoàn tất việc đặt hàng, thông tin đơn hàng sẽ được lưu trữ trong database của hệ thống. 
* Đơn hàng sẽ được đánh số để dễ dàng theo dõi và quản lý.
* Admin sẽ xem qua thông tin đơn hàng và xác nhận tính hợp lệ của đơn hàng, bao gồm kiểm tra:
  * Số lượng sản phẩm
  * Giá cả
  * Mã sản phẩm
  * Thông tin khách hàng
  * Địa chỉ giao hàng 
để đảm bảo rằng đơn hàng được xử lý đúng cách.

2. Xử lý đơn hàng:
* Nếu đơn hàng hợp lệ, admin sẽ phải xử lý đơn hàng. Quá trình này bao gồm: 
  * Kiểm tra số lượng, chất lượng sản phẩm trong kho
  * Phân phối đơn hàng cho đội ngũ vận chuyển
  * Đưa ra quyết định về việc tiếp nhận, từ chối hoặc điều chỉnh đơn hàng

3. Thanh toán và giao hàng:
* Sau khi đơn hàng được xác nhận và xử lý, admin sẽ chạy quá trình thanh toán và giao hàng. 
* Hệ thống thanh toán của cửa hàng sẽ tự động tính toán số tiền phải thu từ khách hàng dựa trên thông tin đơn hàng và giao hàng.
* Admin sẽ kiểm tra tính chính xác của hóa đơn thanh toán và thông báo cho đội ngũ vận chuyển để giao hàng cho khách hàng. 
* Sau đó, đội ngũ giao hàng sẽ thu tiền từ khách hàng và cập nhật lại trạng thái thanh toán trong hệ thống quản lý đơn hàng.
* Admin sẽ nhận được thông báo đã giao hàng và thanh toán từ đội ngũ vận chuyển, xác nhận rằng khách hàng đã thanh toán đầy đủ số tiền theo hóa đơn.

4. Theo dõi và cập nhật đơn hàng:
* Admin cần theo dõi đơn hàng và cập nhật trạng thái của đơn hàng, bao gồm việc cập nhật khi đơn hàng được xác nhận, xử lý, giao hàng thành công và thanh toán đầy đủ. 
* Khi gặp vấn đề trong quá trình xử lý đơn hàng, admin cần phải giải quyết một cách kịp thời, chính xác và hiệu quả để đảm bảo rằng đơn hàng được giao tới khách hàng đúng thời điểm và đầy đủ nhất có thể.

5. Xử lý khiếu nại hoặc trả hàng:
* Nếu khách hàng có khiếu nại hoặc yêu cầu trả hàng, admin cần phải xử lý các trường hợp này một cách chính xác, nhanh chóng và hiệu quả để đảm bảo sự hài lòng của khách hàng

![image](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/assets/105165586/9aab3623-1ba6-4a84-813b-80c052a9e447)
 
</details>

<details>
<summary>9. Chức năng quản lý sản phẩm (admin)</summary>

1. Nhập sản phẩm vào hệ thống:

* Admin tiếp nhận thông tin sản phẩm từ nhà cung cấp và kiểm tra lại thông tin một cách chính xác.+
* Thông tin sản phẩm bao gồm: tên sản phẩm, mã sản phẩm, giá bán, số lượng, mô tả, hình ảnh và danh mục.
* Admin nhập thông tin sản phẩm vào hệ thống và gắn thẻ sản phẩm để dễ dàng quản lý trong kho.

2. Quản lí kho hàng:

* Admin sẽ kiểm tra số lượng sản phẩm trong kho hàng và cập nhật số liệu vào hệ thống.
* Kho hàng sẽ tự động cập nhật bởi hệ thống sau mỗi đơn hàng được giao thành công hoặc được trả về, admin cần phải kiểm tra lại số liệu thực tế so với số liệu hiển thị trên hệ thống. 

3. Cập nhật giá bán sản phẩm:

* Các sản phẩm có giá bán thay đổi theo thời gian và nhân viên quản lí sản phẩm phải luôn cập nhật giá bán mới nhất.
* Khi có chính sách giảm giá hay chạy chương trình khuyến mãi, nhân viên quản lí sản phẩm sẽ cập nhật giá bán theo chính sách đó.

4. Kiểm định và bảo hành sản phẩm:

* Trong quá trình kiểm định sản phẩm, khi sản phẩm cũ hoặc hỏng hóc, admin sẽ xác định số lượng sản phẩm và loại bỏ chúng khỏi danh sách sản phẩm trong hệ thống.
* Nếu sản phẩm còn bảo hành, admin sẽ liên hệ với nhà sản xuất hoặc nhà cung cấp để thực hiện các thủ tục bảo hành để đổi hoặc sửa chữa sản phẩm.

5. Quản lí doanh số sản phẩm:

* Hệ thống sẽ cập nhật số lượng sản phẩm bán ra và tính toán doanh số sản phẩm theo ngày.
* Admin sẽ theo dõi số lượng sản phẩm bán ra và kiểm tra doanh số theo từng sản phẩm hoặc danh mục sản phẩm trên hệ thống theo ngày.
* Dựa vào số liệu doanh số, admin sẽ thực hiện phân tích, đánh giá và điều chỉnh chiến lược bán hàng để tăng doanh số sản phẩm.


![image](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/assets/105165586/68cb0c64-8217-414d-b844-4e2215d35ca0)

</details>