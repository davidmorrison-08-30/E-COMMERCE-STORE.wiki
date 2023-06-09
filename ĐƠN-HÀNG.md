## ✨ĐƠN HÀNG

### Giới thiệu

- Đơn hàng là công cụ được dùng để ghi nhận thông tin đặt hàng của khách hàng

- Mỗi đơn hàng có hai dạng: 

  + Dạng in ra cho khách hàng như một tờ giấy

  + Dạng lưu lại trong database của cửa hàng dưới dạng một object thuộc class Order. Xem class Order tại trang [SƠ ĐỒ CÁC LỚP OBJECT](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/wiki/S%C6%A0-%C4%90%E1%BB%92-C%C3%81C-L%E1%BB%9AP-OBJECT)

### Thông tin của một đơn hàng

- Dạng object thuộc class Order gồm các thông tin:

  + Họ và tên của khách hàng

  + Username và password của khách hàng

  + Số điện thoại của khách hàng 

  + Ngày, tháng, năm đặt hàng

  + Địa chỉ giao hàng

  + Tổng số tiền khách hàng phải trả

  + Trạng thái của đơn hàng: Pending (đơn hàng mới vừa được tạo) hoặc Delivered (hàng đã được giao thành công)

- Dạng in ra cho khách hàng: đầy đủ các thông tin như dạng object trừ username, password và trạng thái của đơn hàng

### Thế nào là một đơn hàng "hợp lệ"?

- Số lượng của mỗi sản phẩm được khách hàng đặt phải nhỏ hơn hoặc bằng tổng số lượng của sản phẩm đó ở trong kho

- Số điện thoại của khách hàng phải thỏa mãn các điều kiện trong mục [Số điện thoại](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/wiki/T%C3%80I-KHO%E1%BA%A2N-USER#s%E1%BB%91-%C4%91i%E1%BB%87n-tho%E1%BA%A1i) của trang [TÀI KHOẢN USER](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/wiki/T%C3%80I-KHO%E1%BA%A2N-USER)

- Địa chỉ giao hàng: phải nằm trong TP.HCM và tra được trên [Google Maps](https://www.google.com/maps)