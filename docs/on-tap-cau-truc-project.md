# Ôn tập cấu trúc project VietCart

Tài liệu này tóm tắt cấu trúc thư mục và chức năng chính của project VietCart để team ôn tập khi báo cáo môn Kiến trúc phần mềm.

## 1. Tổng quan project

VietCart là hệ thống thương mại điện tử được xây dựng theo kiến trúc Microservices.

Thành phần chính:

- Frontend: ReactJS + Vite, nằm trong `frontend/customer-web`.
- Backend: Node.js + ExpressJS, chia thành nhiều service độc lập trong `backend`.
- API Gateway: cổng vào duy nhất cho frontend, nằm trong `backend/api-gateway`.
- Database: MySQL, script khởi tạo nằm trong `database`.
- Cache/scale: Redis và Nginx load balancer cho Cart Service khi chạy chế độ scale.
- Tài liệu và test: nằm trong `docs` và `tests`.

Luồng tổng quát:

```text
Người dùng
  -> frontend/customer-web
  -> backend/api-gateway
  -> các microservice riêng lẻ
  -> database MySQL / Redis / email / thanh toán
```

## 2. Cấu trúc thư mục cấp cao

```text
VietCart/
|-- frontend/              Ứng dụng giao diện người dùng
|-- backend/               Các backend service và API Gateway
|-- database/              Script tạo bảng, seed dữ liệu MySQL
|-- shared/                Hằng số và tiện ích dùng chung cấp project
|-- docs/                  Tài liệu báo cáo, sơ đồ, ghi chú kỹ thuật
|-- scripts/               Script hỗ trợ chạy dev và khởi tạo database
|-- tests/                 Script test tải và báo cáo hiệu năng
|-- docker-compose.yml     Cấu hình chạy backend, Redis, load balancer bằng Docker
|-- package.json           Cấu hình workspace và lệnh npm ở thư mục gốc
|-- .env.example           Mẫu biến môi trường cấp project
`-- README.md              Hướng dẫn tổng quan cách chạy project
```

## 3. Thư mục `frontend`

### `frontend/customer-web`

Đây là ứng dụng web cho khách hàng, được viết bằng ReactJS và Vite.

Chức năng:

- Hiển thị trang chủ, danh sách sản phẩm, chi tiết sản phẩm.
- Cho phép đăng ký, đăng nhập, lưu token đăng nhập.
- Quản lý giỏ hàng, đặt hàng, thanh toán.
- Hiển thị lịch sử đơn hàng, thông báo, trang cá nhân.
- Gọi API đến API Gateway thông qua các file trong `src/api`.

Các thư mục/file quan trọng:

- `src/main.jsx`: điểm khởi động React app.
- `src/App.jsx`: cấu hình route/trang chính của ứng dụng.
- `src/pages`: các màn hình lớn như Home, Login, Cart, Checkout, Admin.
- `src/components`: các component tái sử dụng như Header, Footer, ProductCard, CartItem.
- `src/layouts`: layout chung cho giao diện.
- `src/api`: lớp gọi API đến backend, tách riêng theo từng nghiệp vụ.
- `src/utils`: hàm tiện ích frontend, ví dụ lưu token/auth.
- `src/styles`: CSS chính của giao diện.
- `public/images/products`: ảnh sản phẩm mẫu.
- `vite.config.js`: cấu hình Vite.

Khi báo cáo, có thể nói: frontend không truy cập trực tiếp từng service, mà gọi qua API Gateway để giảm phụ thuộc và tập trung điều phối request.

## 4. Thư mục `backend`

Thư mục `backend` chứa toàn bộ phần server. Project chia backend thành nhiều service nhỏ, mỗi service phụ trách một miền nghiệp vụ riêng.

### 4.1. `backend/api-gateway`

API Gateway là cổng vào duy nhất của backend, chạy mặc định ở port `3000`.

Chức năng:

- Nhận request từ frontend.
- Gắn prefix API như `/api/products`, `/api/cart`, `/api/orders`.
- Chuyển request đến service tương ứng.
- Xử lý middleware chung như CORS, Helmet, logging, rate limit, error middleware.

Cấu trúc:

- `src/server.js`: khởi tạo Express app và gắn các route.
- `src/routes`: các route proxy/điều phối đến từng service.
- `src/config/services.js`: cấu hình địa chỉ các service con.
- `src/middlewares`: middleware xử lý rate limit và lỗi.

Điểm báo cáo: API Gateway giúp frontend chỉ cần biết một địa chỉ backend duy nhất, đồng thời che giấu việc bên trong có nhiều microservice.

### 4.2. `backend/product-service`

Product Service quản lý sản phẩm, chạy mặc định ở port `3001`.

Chức năng:

- Lấy danh sách sản phẩm.
- Lấy chi tiết sản phẩm.
- Quản lý tồn kho.
- Đặt giữ tồn kho khi tạo đơn hàng.
- Dọn dẹp các phiên giữ hàng hết hạn.

Cấu trúc:

- `src/server.js`: khởi động service và route `/products`.
- `src/routes`: định nghĩa endpoint sản phẩm.
- `src/controllers`: nhận request, gọi service, trả response.
- `src/services`: xử lý logic sản phẩm và truy vấn database.
- `src/middlewares`: xác thực khi endpoint cần quyền.
- `src/config/database.js`: kết nối MySQL.

### 4.3. `backend/cart-service`

Cart Service quản lý giỏ hàng, chạy mặc định ở port `3002`.

Chức năng:

- Lấy giỏ hàng của người dùng.
- Thêm sản phẩm vào giỏ.
- Cập nhật số lượng.
- Xóa sản phẩm khỏi giỏ.
- Xóa giỏ hàng sau khi đặt hàng thành công.
- Hỗ trợ cache Redis khi chạy mô hình scale.

Cấu trúc:

- `src/server.js`: khởi động service và route `/cart`.
- `src/routes`: endpoint giỏ hàng.
- `src/controllers`: xử lý request giỏ hàng.
- `src/services`: logic nghiệp vụ giỏ hàng.
- `src/config/database.js`: kết nối MySQL.
- `src/config/redis.js`: kết nối Redis.
- `src/utils/cache.js`: hàm hỗ trợ đọc/ghi/xóa cache.

Điểm báo cáo: Cart Service là ví dụ tốt để nói về cache và scale, vì có `cart-lb` và Redis trong Docker Compose.

### 4.4. `backend/cart-lb`

Đây là cấu hình Nginx load balancer cho Cart Service.

Chức năng:

- Nhận request đến port `3002` khi chạy Docker scale.
- Phân phối request sang nhiều instance Cart Service.
- Minh họa khả năng scale ngang cho microservice.

File chính:

- `nginx.conf`: cấu hình upstream và proxy đến các instance cart-service.

### 4.5. `backend/order-service`

Order Service quản lý đơn hàng, chạy mặc định ở port `3003`.

Chức năng:

- Tạo đơn hàng từ giỏ hàng.
- Gọi Product Service để kiểm tra/giữ tồn kho.
- Gọi Cart Service để lấy hoặc xóa giỏ hàng.
- Gọi User Service để xác thực thông tin người dùng khi cần.
- Gọi Notification Service để tạo thông báo đơn hàng.
- Xử lý event nội bộ liên quan đến đơn hàng.

Cấu trúc:

- `src/server.js`: khởi động service và route `/orders`.
- `src/routes`: endpoint đơn hàng.
- `src/controllers`: nhận request đơn hàng.
- `src/services`: logic tạo và quản lý đơn hàng.
- `src/clients`: các client gọi sang service khác.
- `src/events`: event bus và handler cho luồng xử lý theo sự kiện.
- `src/middlewares`: middleware xác thực.
- `src/config/database.js`: kết nối MySQL.

Điểm báo cáo: Order Service thể hiện sự phối hợp giữa nhiều service trong microservices.

### 4.6. `backend/payment-service`

Payment Service quản lý thanh toán, chạy mặc định ở port `3004`.

Chức năng:

- Tạo yêu cầu thanh toán.
- Tích hợp PayOS qua `payos.service.js`.
- Cập nhật trạng thái thanh toán.
- Gọi Order Service để đồng bộ trạng thái đơn hàng sau khi thanh toán.

Cấu trúc:

- `src/server.js`: khởi động service và route `/payments`.
- `src/routes`: endpoint thanh toán.
- `src/controllers`: xử lý request thanh toán.
- `src/services`: logic thanh toán và PayOS.
- `src/clients`: client gọi Order Service.
- `src/config/database.js`: kết nối MySQL.

### 4.7. `backend/notification-service`

Notification Service quản lý thông báo và email, chạy mặc định ở port `3005`.

Chức năng:

- Tạo thông báo cho người dùng.
- Lấy danh sách thông báo.
- Đánh dấu thông báo đã đọc.
- Gửi email nếu có cấu hình SMTP.
- Nếu chưa cấu hình SMTP, thông báo vẫn được lưu và email có thể bị bỏ qua.

Cấu trúc:

- `src/server.js`: khởi động service và route `/notifications`.
- `src/routes`: endpoint thông báo.
- `src/controllers`: nhận request thông báo.
- `src/services/notification.service.js`: logic lưu và lấy thông báo.
- `src/services/email.service.js`: logic gửi email.
- `src/middlewares`: middleware xác thực.
- `src/config/database.js`: kết nối MySQL.

### 4.8. `backend/user-service`

User Service quản lý tài khoản, chạy mặc định ở port `3006`.

Chức năng:

- Đăng ký tài khoản.
- Đăng nhập.
- Cấp và kiểm tra JWT.
- Lấy/cập nhật thông tin người dùng.
- Gọi Notification Service khi cần tạo thông báo liên quan đến user.

Cấu trúc:

- `src/server.js`: khởi động service và route `/users`.
- `src/routes`: endpoint user.
- `src/controllers`: nhận request user.
- `src/services/user.service.js`: logic đăng ký, đăng nhập, thông tin user.
- `src/services/token.service.js`: tạo và xử lý JWT.
- `src/clients`: client gọi service khác.
- `src/middlewares`: middleware auth và internal API.
- `src/config/database.js`: kết nối MySQL.

### 4.9. `backend/shared`

Thư mục dùng chung bên trong backend.

Chức năng:

- Chứa helper đọc biến môi trường.
- Giảm trùng lặp logic cấu hình giữa các service backend.

File quan trọng:

- `config/loadEnv.js`: tự động load `.env` nếu có, nếu không có thì dùng `.env.example`.

## 5. Thư mục `database`

Thư mục `database` chứa các file SQL để tạo database, tạo bảng và seed dữ liệu.

File chính:

- `init.sql`: script tổng hợp dùng khi chạy `npm run db:init`.
- `ecommerce_db.sql`: database tổng thể.
- `user-service.sql`: bảng liên quan đến user.
- `product-service.sql`: bảng sản phẩm và tồn kho.
- `cart-service.sql`: bảng giỏ hàng.
- `order-service.sql`: bảng đơn hàng.
- `payment-service.sql`: bảng thanh toán.
- `notification-service.sql`: bảng thông báo.

Điểm báo cáo: mặc dù backend chia microservices, project vẫn dùng MySQL để lưu trữ dữ liệu. Các file SQL được tách theo service để thể hiện ranh giới dữ liệu của từng miền nghiệp vụ.

## 6. Thư mục `shared`

Thư mục `shared` ở cấp gốc chứa hằng số và tiện ích có thể dùng chung trong project.

Cấu trúc:

- `shared/constants`: các hằng số trạng thái/định danh dùng chung.
- `shared/utils`: các hàm hỗ trợ response và error.

Ví dụ:

- `orderStatus.js`: trạng thái đơn hàng.
- `paymentStatus.js`: trạng thái thanh toán.
- `notificationType.js`: loại thông báo.
- `response.js`: format response chung.
- `error.js`: format lỗi chung.

Điểm báo cáo: `shared` giúp các service thống nhất cách đặt trạng thái và format dữ liệu, tránh mỗi service tự định nghĩa một kiểu riêng.

## 7. Thư mục `docs`

Thư mục `docs` chứa tài liệu phục vụ báo cáo và sơ đồ kiến trúc.

Nội dung:

- `project-structure.md`: tóm tắt cấu trúc project.
- `directory.md`: cây thư mục ngắn gọn.
- `cart-scale-cache.md`: ghi chú về Cart Service scale/cache.
- `member-03.md`, `member-05.md`: nội dung theo phân công thành viên.
- `diagrams`: sơ đồ kiến trúc, database ER, microservices.

Điểm báo cáo: đây là nơi tổng hợp tài liệu lý thuyết, sơ đồ và nội dung trình bày, không phải code chạy trực tiếp.

## 8. Thư mục `scripts`

Thư mục `scripts` chứa các script Node.js hỗ trợ thao tác project.

File chính:

- `dev.mjs`: chạy frontend và các backend service cùng lúc khi gõ `npm run dev`.
- `dev-scale.mjs`: chạy mô hình scale Cart Service bằng Docker Compose và frontend local.
- `db-init.mjs`: reset và seed database từ file SQL.

Điểm báo cáo: các script này giúp team demo nhanh, không cần mở từng terminal để chạy từng service.

## 9. Thư mục `tests`

Thư mục `tests` chứa các script load testing và kết quả đánh giá hiệu năng.

Cấu trúc:

- `tests/load-testing`: script test tải cho từng nhóm API.
- `payloads`: dữ liệu mẫu gửi lên API khi test POST/PUT.
- `results`: kết quả test đã sinh ra.
- `evidence`: bằng chứng, report, output mẫu cho báo cáo.

Chức năng:

- Test health check.
- Test user, product, cart, order, notification.
- Chạy so sánh trước/sau cải tiến cache/scale.
- Tạo bằng chứng hiệu năng phục vụ chương kiểm thử.

## 10. Các file cấu hình ở thư mục gốc

### `package.json`

Quản lý workspace npm và các lệnh chạy project.

Lệnh hay dùng:

- `npm install`: cài dependency cho workspace.
- `npm run dev`: chạy toàn bộ frontend và backend.
- `npm run db:init`: khởi tạo/reset database.
- `npm run dev:scale`: chạy chế độ Cart Service scale/cache.
- `npm run build:frontend`: build frontend để kiểm tra lỗi.

### `docker-compose.yml`

Cấu hình Docker cho mô hình backend scale.

Thành phần:

- Redis.
- API Gateway.
- Product, Order, Payment, Notification, User Service.
- 3 instance Cart Service.
- Nginx `cart-lb` dùng để cân bằng tải cho Cart Service.

### `.env.example`

File mẫu biến môi trường. Các service có `.env.example` riêng trong thư mục của mình.

Dùng để cấu hình:

- Port service.
- Thông tin MySQL.
- URL service khác.
- Redis URL.
- SMTP email.
- Cấu hình thanh toán.

### `README.md`

Hướng dẫn tổng quan:

- Công nghệ sử dụng.
- Cách cài dependency.
- Cách khởi tạo database.
- Cách chạy project.
- Tài khoản demo.
- Cách chạy test/scale.

## 11. Bảng tóm tắt các service

| Service | Thư mục | Port mặc định | Vai trò |
| --- | --- | --- | --- |
| Frontend | `frontend/customer-web` | `5173` | Giao diện người dùng |
| API Gateway | `backend/api-gateway` | `3000` | Cổng vào duy nhất cho frontend |
| Product Service | `backend/product-service` | `3001` | Quản lý sản phẩm và tồn kho |
| Cart Service | `backend/cart-service` | `3002` | Quản lý giỏ hàng, hỗ trợ Redis cache |
| Order Service | `backend/order-service` | `3003` | Tạo và quản lý đơn hàng |
| Payment Service | `backend/payment-service` | `3004` | Xử lý thanh toán |
| Notification Service | `backend/notification-service` | `3005` | Lưu thông báo và gửi email |
| User Service | `backend/user-service` | `3006` | Đăng ký, đăng nhập, JWT, thông tin user |
| Redis | Docker Compose | `6379` | Cache cho Cart Service |
| MySQL | XAMPP/local | `3306` | Lưu trữ dữ liệu |

## 12. Gợi ý nói khi thuyết trình

1. Project được chia theo microservices, mỗi service phụ trách một miền nghiệp vụ riêng.
2. Frontend chỉ giao tiếp với API Gateway, không cần biết địa chỉ từng service.
3. API Gateway điều phối request đến Product, Cart, Order, Payment, Notification và User Service.
4. Mỗi service có cấu trúc gần giống nhau: `server.js`, `routes`, `controllers`, `services`, `config`.
5. `controllers` nhận request và trả response; `services` xử lý logic nghiệp vụ; `config` cấu hình database/môi trường.
6. Các service có thể gọi nhau thông qua thư mục `clients`, ví dụ Order Service gọi Cart/Product/Notification/User.
7. Cart Service có điểm nâng cao là Redis cache và có thể scale thành nhiều instance qua Nginx load balancer.
8. Database script được tách theo service để thể hiện ranh giới dữ liệu.
9. Thư mục `tests/load-testing` dùng để chứng minh khả năng kiểm thử tải và so sánh hiệu năng.
10. Thư mục `docs` là nơi tổng hợp sơ đồ và tài liệu phục vụ báo cáo.

## 13. Câu trả lời nhanh khi bị hỏi

**Vì sao cần API Gateway?**

Để frontend chỉ gọi một cổng duy nhất, đồng thời tập trung xử lý routing, middleware, bảo mật cơ bản, rate limit và che giấu kiến trúc service bên trong.

**Vì sao chia thành nhiều service?**

Để mỗi phần nghiệp vụ độc lập hơn, dễ bảo trì, test, scale và phân công thành viên dễ dàng hơn.

**Service nào phối hợp nhiều nhất?**

Order Service, vì khi tạo đơn hàng nó cần làm việc với giỏ hàng, sản phẩm, người dùng và thông báo.

**Service nào thể hiện cache/scale?**

Cart Service, vì có Redis cache và `cart-lb` để cân bằng tải giữa nhiều instance.

**Frontend nằm ở đâu?**

Trong `frontend/customer-web`, viết bằng ReactJS + Vite.

**Database nằm ở đâu?**

Script SQL nằm trong `database`, còn MySQL chạy local bằng XAMPP hoặc cấu hình tương đương.

**Chạy project bằng lệnh nào?**

Chạy `npm install`, sau đó `npm run db:init` neu can tao database mau, roi `npm run dev`.
