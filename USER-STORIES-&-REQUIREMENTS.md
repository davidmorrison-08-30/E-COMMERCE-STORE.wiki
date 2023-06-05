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

- Có chức năng đánh giá sản phẩm sau khi đặt order, không có sự kiểm duyệt nào đối với đánh giá. Nhân viên của công ty phải trả lời mọi đánh giá

của tôi

## ✨REQUIREMENTS

- Tạo tài khoản: Nhấn vào nút 'Tạo tài khoản' ở góc bên phải trên cùng của website -> Chuyển sang trang khác thực hiện đăng ký tài khoản -> user nhập thông tin theo đúng format được quy định bởi administrator (Xem mục [TÀI KHOẢN USER](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/wiki/T%C3%80I-KHO%E1%BA%A2N-USER) để biết format đó) -> Sau khi điền xong hết tất cả thông tin, user nhấn vào 'Đăng ký' -> Thông tin được lưu xuống database -> Hiện ra thông tin của user để xem lại -> Nếu muốn chỉnh sửa thông tin thì nhấn vào 'Chỉnh sửa' ở góc cuối bên phải màn hình. Nếu không chỉnh sửa thì nhấn 'Hủy' để trở lại trang chủ

![Create an account4](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/assets/126219192/11a194bc-6506-426d-8304-57f6311b2338)








- Thao tác khi thực hiện chức năng xem thông tin cá nhân:

  - User nhấn chọn vào mục 'Xem thông tin cá nhân' -> Màn hình hiện ra thông tin khách hàng đã đăng ký trước đó -> Khách hàng kiểm tra thông tin -> Có thực hiện thay đổi không (Nếu không thì nhấn nút 'Hủy' -> màn hình trở về trang chủ) (Nếu có thì nhấn nút chỉnh sửa ở góc dưới cùng bên trái kế cạnh nút 'chỉnh sửa') -> chỉnh sửa lại thông tin cá nhân -> hệ thống kiểm tra lại thông tin -> Kiểm tra thông tin có hợp lệ không?(Nếu hợp lệ thì sẽ cập nhật vào database) (Nếu không hợp lệ thì hệ thống sẽ hiện lên thông báo -> (nếu chỉnh sửa thì nhập lại thông tin -> hệ thống sẽ cập nhật lại) (Nếu không muốn nhập lại thông tin mà muốn giữ nguyên như thông tin ban đầu thì bỏ qua -> kết thúc quá trình)) -> thực hiện thao tác chỉnh sửa xong thì nhấn nút 'Lưu'

![Show info and edit_NOW1](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/assets/126219192/8c0b7228-1a4b-4875-b699-03cb1187a28f)

- Có ràng buộc của mỗi trường thông tin: điền thông tin không đúng format thì ở trong khung của mỗi trường sẽ có dấu tick đỏ, kèm theo ở phía dưới khung sẽ có hướng dẫn cách viết và yêu cầu (theo như format trong trang [TÀI KHOẢN USER](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/wiki/T%C3%80I-KHO%E1%BA%A2N-USER)) (chữ viết màu đỏ)

- Khách hàng muốn mua hoặc xem sản phẩm có thể bấm chọn vào ô 'Tìm kiếm' sản phẩm mong muốn -> hiện ra hình ảnh kèm thông tin của sản phẩm (tên sản phẩm, hãng, giá cả, hình minh họa, thông số kỹ thuật)

![Products3](https://github.com/davidmorrison-08-30/E-COMMERCE-STORE/assets/126219192/05a6555f-c529-4e8f-b787-8123c3e0720b)





- Nếu muốn tiện lợi hơn, khách hàng có thể bấm chọn lọc sản phẩm theo thông tin cơ bản (SP, hãng, giá, tiện ích, đặc điểm của mỗi loại SP) mà trang web đã cung cấp sẵn => lúc này kết quả sản phẩm hiện ra sẽ được lọc ra gần sát với thông tin sản phẩm mà KH chọn. Ví dụ: khách hàng chọn mua tivi thì sẽ thực hiện chọn để lọc ra kết quả nhanh nhất: bấm vào mục tivi -> hãng -> giá -> độ phân giải -> loại tivi -> tiện ích

- Thao tác khi mua hàng online: Nhấn vào nút “Mua ngay” -> nhấn vào nút ”Địa chỉ giao hàng” -> khách hàng điền đầy đủ thông tin cần thiết để shop có thể liên lạc. Sau đó chọn hình thức thanh toán để xác nhận đơn hàng -> nhấn nút 'Xác nhận đơn hàng' ở góc cuối bên phải màn hình để xác nhận hóa đơn -> Xuất hóa đơn -> Hiện ra màn hình thông báo đơn hàng đã được tạo thành công (kèm theo thông tin ...). Nếu khách hàng không mua thì nhấn nút 'Hủy' ở bên cạnh nút 'Xác nhận đơn hàng'

- Đơn hàng sau khi tạo thành công sẽ không thể chỉnh sửa được nữa. Nếu khách hàng có sai sót trong khi điền thông tin thì có thể liên hệ với administrator thông qua số điện thoại ở cuối website

- Nếu muốn xem chi tiết các thông tin: thông số kỹ thuật, chức năng, hình thức trả tiền... thì phải bấm vào sản phẩm đó

- Ngay tại trang chủ website: có hiện sẵn tất cả các sản phẩm (kèm các thông tin cơ bản của SP) -> user nhấn chọn vào và tiến hành quá trình mua sản phẩm

- Thao tác thêm sản phẩm vào giỏ hàng: khách hàng nhấn vào xem thông tin chi tiết của sản phẩm -> Nếu mua thì nhấn chọn vào sản phẩm -> sản phẩm được thêm vào -> số lượng sản phẩm sẽ tăng lên. Nếu còn phân vân chưa mua thì KH tiếp tục chọn những SP khác thêm vào giỏ hàng -> Muốn xem chi tiết giỏ hàng thì nhấn vào 'Thêm vào giỏ hàng ' sẽ thấy hiện DS các SP đã được KH thêm vào -> Nếu muốn mua SP nào thì bấm tick vào ô vuông bên góc phải mỗi SP.

- Xoá: Nếu không chọn mua thì nhấn nút 'Xoá ' nằm bên cạnh ô vuông tick chọn -> sản phẩm bị xoá đi -> số lượng sản phẩm giảm xuống

- Phía dưới cùng của trang thông chi tiết SP có phần để KH viết comment và đánh giá sao cho SP. Tại đây KH sẽ viết đánh giá cho SP, có thể upload hình ảnh của SP sau khi sử dụng lên