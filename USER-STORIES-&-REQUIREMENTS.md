## ✨USER STORIES

Với tư cách là một khách hàng không am hiểu về công nghệ, tôi muốn website:

- Giao diện phải đơn giản, rõ ràng, màu sắc ôn hòa

- Việc đăng ký và đăng nhập tài khoản trên website của cửa hàng phải dễ dàng và tiết kiệm thời gian, không phức tạp và cầu kỳ

- Cho tôi xem thông tin cá nhân và tài khoản của mình trên website. Tôi cũng có thể thực hiện chỉnh sửa những thông tin ấy. Thông tin có thể xem
bao gồm: Họ và Tên, số điện thoại, username, password

- Có chức năng nhập sản phẩm mình muốn tìm kiếm 

- Các sản phẩm phải được trình bày gọn gàng, có đầy đủ hình ảnh minh họa, giá cả và các thông số kỹ thuật cần thiết

- Có một "giỏ hàng" online để mua hàng, việc thêm sản phẩm vào giỏ hàng diễn ra chỉ cần một cú click

- Việc thanh toán phải diễn ra thật dễ dàng, nhanh gọn lẹ, thông tin thanh toán do tôi nhập vào được cửa hàng tiếp nhận một cách chính xác và đầy đủ

- Có chức năng đánh giá sản phẩm sau khi đặt order, không có sự kiểm duyệt nào đối với đánh giá.

- Phải hiển thị rõ các kênh liên lạc với cửa hàng gồm: số điện thoại và email.

## ✨REQUIREMENTS

- Tạo tài khoản: Nhấn vào nút 'Đăng ký'  -> Chuyển sang trang khác thực hiện đăng ký tài khoản -> user nhập thông tin theo đúng format được quy định bởi administrator (Xem mục [TÀI KHOẢN USER](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/wiki/T%C3%80I-KHO%E1%BA%A2N-USER) để biết format đó) -> Sau khi điền xong hết tất cả thông tin, user nhấn vào 'Đăng ký' -> trở về trang chủ

![image](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/assets/69495668/77e54acc-22aa-493e-b5d4-b5a8912a0761)

- Đăng nhập: Nhấn vào nút 'Đăng nhập' -> Nhập username và password -> đúng thì redirect về trang chủ, sai thì báo lỗi và yêu cầu nhập lại

![image](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/assets/69495668/c7aa9be3-d6aa-481e-a17e-225c11faf9ac)

![image](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/assets/69495668/36b0e0f9-f1c8-4e4c-b6b2-c6a36075761c)

- Thao tác khi thực hiện chức năng xem thông tin tài khoản:

  - User nhấn chọn biểu tượng ở góc phải bên trên

![image](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/assets/69495668/b8f47c0c-f601-4e4b-8558-442f4194d36e)

  - User có thể xem những thông tin: Họ và tên, Username, độ dài Password và số đơn hàng đã đặt nhưng không thể chỉnh sửa

![image](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/assets/69495668/da5b0a1d-8134-408f-9f87-1cf9a4a4259a)


- Ngay tại trang chủ website: có hiện sẵn tất cả các sản phẩm  -> click vào để chuyển sang trang khác nói về chi tiết sản phẩm

![image](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/assets/69495668/e83f5c78-74ef-4a39-bb41-408b5af937cb)

- Khách hàng cũng có thể nhập truy vấn vào thanh tìm kiếm để tìm kiếm sản phẩm mình mong muốn -> hiện ra tất cả sản phẩm có liên quan đến câu truy vấn

![image](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/assets/69495668/5fb190ed-af3d-4ae7-8f69-379a0f22ffb0)
![image](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/assets/69495668/b99f903b-5251-4ec6-9727-76e2da9a6097)

- Khách hàng click vào hình ảnh của sản phẩm để được redirect đến trang chi tiết sản phẩm

![image](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/assets/69495668/d26f08f3-f326-464e-93df-a89b25e948b2)


- Thao tác thêm sản phẩm vào giỏ hàng: click "Thêm vào giỏ hàng". Nếu muốn mua thêm nhiều số lượng thì click dấu +. Nếu muốn giảm số lượng mua thì click dấu -

![image](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/assets/69495668/756a78ec-d9f8-46de-a81e-986b6ba4dad5)

- Nhấn vào "Giỏ hàng" để vào trang giỏ hàng xem các sản phẩm đã thêm vào giỏ hàng và chuẩn bị được thanh toán

![image](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/assets/69495668/654e37b2-65e3-4a41-82c1-83be44a22085)

- Nhấn vào nút "Thanh toán" để tiến hành điền thông tin đơn hàng

![image](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/assets/69495668/9fe706fa-ab45-488e-bae3-a6e05eb214b1)

- Nhấn vào nút "Thanh toán" để tạo đơn hàng. Đơn hàng sau khi tạo thành công sẽ không thể chỉnh sửa được nữa. Nếu khách hàng có sai sót trong khi điền thông tin thì có thể liên hệ với administrator thông qua số điện thoại ở cuối website

- Vào trang "Đơn hàng" để xem các Đơn hàng chưa được giao (Pending) và các đơn hàng đã được giao

![image](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/assets/69495668/e1df1d6b-9e9c-4e18-8d8f-e76cbe9998ec)
![image](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/assets/69495668/bd0fb991-7114-462f-9792-38b6ce5a7c65)


- Phía dưới cùng của trang thông tin chi tiết của mỗi sản phẩm có phần để user viết comment và đánh giá sao cho SP. Tại đây khách hàng sẽ viết đánh giá cho sản phẩm