Phân tích nguyên nhân

Trong cấu hình hiện tại:

.authorizeHttpRequests(authorize -> authorize
.requestMatchers("/").permitAll()
.anyRequest().authenticated()
)

Spring Security xử lý request theo thứ tự các rule được khai báo.

requestMatchers("/") → cho phép truy cập trang chủ.
anyRequest().authenticated() → tất cả request còn lại chỉ cần đăng nhập là được truy cập.

Do không có quy tắc nào kiểm tra quyền ADMIN đối với /admin/**, nên sau khi người dùng đăng nhập thành công:

Tài khoản user (ROLE_USER) → đã xác thực.
/admin/orders không khớp với /.
Request được xử lý bởi anyRequest().authenticated().
Điều kiện duy nhất là đã đăng nhập ⇒ được phép truy cập.
Nguyên nhân gốc rễ

Hệ thống hiện tại chỉ thực hiện Authentication (xác thực) mà chưa thực hiện Authorization (phân quyền).

Nói cách khác:

Đã kiểm tra "Bạn là ai?"
Chưa kiểm tra "Bạn có quyền làm gì?"

Vì vậy người dùng thường vẫn truy cập được /admin/orders.