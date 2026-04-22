1. Tại sao gọi là "Starter"?
   Trong thế giới Spring trước đây, việc khởi tạo một dự án Web giống như việc bạn phải tự đi chợ mua từng linh kiện về để lắp ráp một chiếc máy tính: thiếu một con ốc (thư viện) hay nhầm phiên bản là máy không chạy.

spring-boot-starter-web được gọi là một Starter vì nó đóng vai trò là một "giỏ hàng đã được soạn sẵn". Thay vì bắt bạn phải nhớ và khai báo hàng chục dòng phụ thuộc (dependencies) trong file pom.xml hoặc build.gradle, Spring Boot gom tất cả chúng lại vào một "gói lớn".

Quản lý phụ thuộc bắc cầu (Transitive Dependencies): Bạn chỉ cần gọi tên "Starter", nó sẽ tự động kéo theo tất cả các thư viện cần thiết khác để chạy một ứng dụng Web.

Đảm bảo tính tương thích: Mọi thư viện bên trong Starter đã được Spring Team kiểm tra kỹ lưỡng để đảm bảo chúng "hòa hợp" với nhau về phiên bản, loại bỏ hoàn toàn nỗi lo xung đột phiên bản (Dependency Hell).

2. Những thư viện "nhỏ lẻ" nào được gom vào đây?
   Nếu không có spring-boot-starter-web, bạn sẽ phải tự tay khai báo thủ công một danh sách dài dằng dặc. Cụ thể, Starter này giúp bạn "né" được việc khai báo các nhóm thư viện sau:

A. Web Framework & MVC
Đây là thành phần cốt lõi để xử lý các Request và Response.

spring-web: Các thành phần cơ bản cho hạ tầng web.

spring-webmvc: Cung cấp mô hình Model-View-Controller, giúp bạn sử dụng các Annotation quen thuộc như @RestController, @RequestMapping.

B. Embedded Container (Server nhúng)
Ngày xưa bạn phải cài đặt Tomcat riêng trên máy, rồi deploy file WAR vào. Với Starter này:

spring-boot-starter-tomcat: Tích hợp sẵn một server Tomcat chạy ngầm bên trong ứng dụng. Bạn chỉ cần chạy hàm main là web "lên nhạc".

C. JSON Processing (Jackson)
Để ứng dụng có thể hiểu và trả về dữ liệu JSON (đặc biệt quan trọng cho REST API):

jackson-databind, jackson-datatype-jdk8, jackson-module-parameter-names: Giúp tự động chuyển đổi từ Java Object sang JSON và ngược lại.

D. Validation (Xác thực dữ liệu)
Mặc dù từ phiên bản Spring Boot 2.3, spring-boot-starter-validation đã được tách ra riêng, nhưng trong các bản cũ hoặc thông qua các phụ thuộc gián tiếp, nó giúp bạn kiểm tra dữ liệu đầu vào (như @NotNull, @Size).

E. Cấu hình mặc định (Auto-Configuration)
spring-boot-starter: Bản thân nó cũng kéo theo gói starter cơ bản bao gồm Logging (Logback, SLF4J) và hỗ trợ YAML/Properties.