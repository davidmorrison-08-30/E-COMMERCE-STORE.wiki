# ✨TÀI KHOẢN USER

## Giới thiệu

- Tạo tài khoản người dùng trên website là một quy trình đơn giản và dễ hiểu, cho phép khách hàng truy cập nhiều tính năng, bao gồm mua sản phẩm và cung cấp phản hồi. Trang wiki này sẽ hướng dẫn bạn các bước liên quan đến việc tạo tài khoản người dùng, bao gồm các yêu cầu về tên người dùng, mật khẩu và số điện thoại

## Yêu cầu đối với việc tạo tài khoản người dùng

- Để bảo đảm quy trình tạo tài khoản người dùng an toàn và hiệu quả, một số yêu cầu và nguyên tắc nhất định được áp dụng cho từng thành phần của form tạo tài khoản

### Họ và Tên

- Họ và tên của user

### Username

- Username đóng vai trò là mã định danh duy nhất cho mỗi người dùng trên trang web của chúng tôi

- Username có thể chứa bất kỳ loại ký tự Unicode nào, cho phép linh hoạt và cá nhân hóa

- Khoảng trắng ở đầu và cuối username sẽ tự động bị xóa để tránh bất kỳ lỗi ngẫu nhiên nào, ví dụ như:
  + Vấn đề log in: Nếu người dùng vô tình thêm dấu cách trước hoặc sau username dự kiến của họ, điều đó có thể gây ra sự cố đăng nhập. Hệ thống có thể không tìm thấy username, dẫn đến lỗi xác thực và ngăn người dùng truy cập vào tài khoản của họ
  + Nhầm lẫn và không nhất quán: khoảng trắng trong username có thể gây nhầm lẫn và không nhất quán, đặc biệt nếu hệ thống xử lý usernam có dấu cách khác với username không có dấu cách. Nó có thể dẫn đến những khó khăn trong việc tìm kiếm, kết hợp và xác định tài khoản user
  + Lưu trữ và truy xuất dữ liệu: Lưu trữ username có khoảng trắng ở đầu hoặc ở cuối có thể tạo ra những phức tạp không cần thiết trong cơ sở dữ liệu. Nó có thể ảnh hưởng đến các hoạt động truy xuất dữ liệu và có khả năng gây ra sự cố khi thực hiện các truy vấn tìm kiếm hoặc các hoạt động cơ sở dữ liệu khác
  + User's experience: khoảng trắng trong username cũng có thể tác động tiêu cực đến trải nghiệm của user. User có thể vô tình bao gồm khoảng trắng mà không nhận ra điều đó, dẫn đến sự thất vọng và bối rối khi họ gặp sự cố đăng nhập tài khoản

- Các khoảng trắng liên tiếp trong username được cô đọng thành một khoảng trắng duy nhất để duy trì sự rõ ràng và thống nhất

### Password

- Password là yếu tố cần thiết để bảo mật tài khoản, bảo vệ thông tin cá nhân của bạn

- Password phải là một chuỗi chứa tối thiểu 12 ký tự và có thể bao gồm bất kỳ loại ký tự Unicode nào, kể cả khoảng trắng

- Password phải bắt đầu bằng một chữ hoa hoặc chữ thường

- Khuyến cáo user nên đặt password mạnh. Một password mạnh có các đặc điểm như sau:

  + Độ dài: thường là tối thiểu 12 ký tự trở lên. Password càng dài thì càng khó crack
  + Độ phức tạp: bao gồm sự kết hợp giữa chữ hoa và chữ thường, số và các ký tự đặc biệt (!?#@%*&...). Điều này làm cho password khó đoán và khó crack
  + Tính ngẫu nhiên: không bao gồm các mẫu dễ đoán hoặc thứ tự phổ biến. Thay vào đó, password được tạo bằng cách sử dụng tổ hợp ký tự ngẫu nhiên
  + Duy nhất: password không được tái sử dụng trên các ứng dụng hoặc nền tảng khác (VD: Google, Facebook, Twitter, etc.). Mỗi tài khoản phải có một password duy nhất và riêng biệt để ngăn chặn truy cập trái phép trong trường hợp một tài khoản của ứng dụng hoặc nền tảng khác bị xâm phạm

### Số điện thoại

- Số điện thoại được yêu cầu cho mục đích nhận dạng tài khoản và liên lạc

- Số điện thoại phải là một dãy các chữ số từ 0 đến 9

- Mã vùng điện thoại mặc định cho số điện thoại được đặt làm mã quốc gia của Việt Nam (+84)

- Không cần xác minh số điện thoại trong quá trình tạo tài khoản

## Các bước tạo tài khoản user

- Truy cập mục tạo tài khoản trên website của cửa hàng

- Điền các thông tin cần thiết vào form tạo tài khoản:

  + User nhập username mong muốn của mình, chú ý đến các nguyên tắc đã được đề cập ở trên
  + Tạo một password mạnh, an toàn và đáp ứng các nguyên tắc đã được đề cập ở trên
  + Xác nhận lại password để bảo đảm sự chính xác và tránh lỗi đánh máy
  + Nhập số điện thoại của bạn, mã vùng +84 được mặc định thêm vào đầu số điện thoại

- Kiểm tra lại các thông tin đã nhập

- Nhấn vào nút "Tạo tài khoản" để gửi yêu cầu tạo tài khoản 

- Sau khi tạo tài khoản thành công, user sẽ nhận được thông báo xác nhận cho biết tài khoản đã được tạo, "Bạn đã tạo tài khoản thành công. Vui lòng vào lại website và đăng nhập bằng username và password vừa tạo"

- Giờ đây, user có thể đăng nhập bằng username và password của mình để truy cập đầy đủ các chức năng có sẵn trên website
