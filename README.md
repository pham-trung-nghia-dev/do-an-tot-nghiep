# HỆ THỐNG QUẢN LÝ THỦ TỤC HÀNH CHÍNH TRỰC TUYẾN - E-WARD

## 📋 Giới thiệu

**E-WARD** là hệ thống quản lý thủ tục hành chính trực tuyến được phát triển cho Ủy ban nhân dân Phường ABC, thuộc Đại học Công nghiệp TP.HCM. Hệ thống cho phép công dân thực hiện các thủ tục hành chính trực tuyến một cách nhanh chóng, tiện lợi và minh bạch.

🌐 **Website:** [https://ewardabc.online/](https://ewardabc.online/)

## 🎯 Mục tiêu

- Số hóa các thủ tục hành chính, giảm thiểu thời gian chờ đợi
- Tăng tính minh bạch trong quy trình xử lý hồ sơ
- Cung cấp dịch vụ công trực tuyến 24/7
- Quản lý hiệu quả quy trình từ tiếp nhận đến trả kết quả
- Tích hợp thanh toán trực tuyến qua VNPay

---

## 🛠️ Công nghệ sử dụng

- **Backend:** Laravel 12 (PHP 8.2+)
- **Frontend:** Blade Templates, JavaScript, jQuery, Bootstrap
- **Database:** MySQL
- **Cache:** Redis
- **Payment:** VNPay Gateway
- **Email:** SMTP (Gửi thông báo, OTP)
- **Export:** PhpSpreadsheet (Excel)

---

## 👥 Đối tượng sử dụng và chức năng

### 1. 👤 CÔNG DÂN / TỔ CHỨC

#### 1.1. Đăng ký và Đăng nhập
- **Đăng ký tài khoản:** Đăng ký bằng email, xác thực OTP qua email
- **Đăng nhập:** Đăng nhập bằng email và mật khẩu
- **Quên mật khẩu:** Yêu cầu đổi mật khẩu, xác thực OTP
- **Quản lý thông tin cá nhân:** Cập nhật thông tin, CCCD, địa chỉ

#### 1.2. Nộp hồ sơ trực tuyến
- **Xem danh sách dịch vụ:** Duyệt các thủ tục hành chính (TTHC) theo lĩnh vực
- **Tìm kiếm dịch vụ:** Tìm kiếm TTHC theo tên, lĩnh vực
- **Xem chi tiết TTHC:** 
  - Thông tin thủ tục
  - Thành phần hồ sơ cần thiết
  - Giấy tờ yêu cầu (bản chính, bản sao)
  - Lệ phí
  - Thời hạn giải quyết
  - Cách thức thực hiện
- **Điền form trực tuyến:** Điền thông tin vào form động được cấu hình
- **Upload tài liệu:** Tải lên các giấy tờ cần thiết (PDF, DOCX, JPG, PNG)
- **Thanh toán lệ phí:** Thanh toán trực tuyến qua VNPay
- **Xác nhận nộp hồ sơ:** Nhận mã hồ sơ xử lý (maHSXL)

#### 1.3. Đặt lịch hẹn nộp hồ sơ trực tiếp
- **Xem lịch trống:** Xem các khung giờ còn trống
- **Đặt lịch hẹn:** Chọn ngày, giờ, quầy làm việc
- **Nhận mã QR:** Nhận mã QR để check-in tại quầy
- **Xem lịch hẹn:** Xem danh sách lịch hẹn đã đặt
- **Hủy lịch hẹn:** Hủy lịch hẹn (nếu chưa check-in)
- **Nhận thông báo nhắc nhở:** Email nhắc nhở trước ngày hẹn

#### 1.4. Tra cứu hồ sơ
- **Tra cứu công khai:** Tra cứu bằng mã hồ sơ và số CCCD (không cần đăng nhập)
- **Xem trạng thái:** Xem chi tiết trạng thái xử lý hồ sơ
- **Xem lịch sử:** Xem lịch sử thay đổi trạng thái

#### 1.5. Quản lý hồ sơ của tôi
- **Danh sách hồ sơ:** Xem tất cả hồ sơ đã nộp
- **Lọc và tìm kiếm:** Lọc theo trạng thái, tìm theo mã hồ sơ, tên dịch vụ
- **Chi tiết hồ sơ:**
  - Thông tin hồ sơ
  - Trạng thái hiện tại
  - Lịch sử xử lý
  - Tài liệu đã nộp
  - Tài liệu kết quả (khi hoàn thành)
  - Ghi chú từ cán bộ
- **Bổ sung tài liệu:** Upload thêm tài liệu khi được yêu cầu
- **Rút hồ sơ:** Yêu cầu dừng xử lý hồ sơ
- **Đánh giá dịch vụ:** Đánh giá và phản hồi sau khi hoàn thành

#### 1.6. Thanh toán
- **Lịch sử thanh toán:** Xem tất cả giao dịch thanh toán
- **Chi tiết giao dịch:** Xem thông tin chi tiết từng giao dịch
- **Xuất hóa đơn:** Tải hóa đơn PDF

#### 1.7. Thông báo
- **Xem thông báo:** Xem tất cả thông báo từ hệ thống
- **Đánh dấu đã đọc:** Đánh dấu thông báo đã đọc
- **Thông báo real-time:** Nhận thông báo khi có cập nhật hồ sơ

#### 1.8. Đánh giá dịch vụ
- **Xem đánh giá công khai:** Xem đánh giá của công dân khác về các dịch vụ
- **Đánh giá dịch vụ:** Đánh giá sau khi hoàn thành thủ tục
- **Lịch sử đánh giá:** Xem các đánh giá đã gửi

#### 1.9. Hỗ trợ
- **Câu hỏi thường gặp (FAQ):** Xem các câu hỏi và câu trả lời
- **Trợ lý ảo:** Chat với chatbot để được hỗ trợ
- **Liên hệ:** Gửi yêu cầu hỗ trợ

---

### 2. 🏢 CÁN BỘ MỘT CỬA

#### 2.1. Dashboard
- **Thống kê tổng quan:**
  - Tổng số hồ sơ
  - Hồ sơ mới hôm nay
  - Hồ sơ chờ tiếp nhận
  - Hồ sơ đang xử lý
  - Lịch hẹn hôm nay
- **Biểu đồ thống kê:** Biểu đồ hồ sơ theo tháng, theo trạng thái

#### 2.2. Quản lý hồ sơ
- **Danh sách hồ sơ:**
  - Hồ sơ chờ tiếp nhận (trạng thái 1, 11)
  - Hồ sơ đã tiếp nhận (trạng thái 2)
  - Hồ sơ yêu cầu bổ sung (trạng thái 4)
  - Hồ sơ đã xử lý xong (trạng thái 8)
  - Hồ sơ đã trả kết quả (trạng thái 9)
  - Tất cả hồ sơ
- **Tiếp nhận hồ sơ:**
  - Tiếp nhận hồ sơ trực tuyến (trạng thái 1 → 2)
  - Xác nhận hoàn thành hồ sơ nhận trực tiếp (trạng thái 11 → 2)
  - Tính ngày hẹn trả tự động dựa trên thời hạn TTHC
- **Xác nhận hoàn thành:** Xác nhận hồ sơ đã đủ điều kiện, chuyển sang cán bộ thụ lý
- **Chuyển thụ lý:** Phân công hồ sơ cho cán bộ thụ lý cụ thể
- **Chuyển lãnh đạo:** Chuyển hồ sơ lên lãnh đạo phê duyệt (khi cần)
- **Dừng xử lý:** Dừng xử lý khi công dân yêu cầu rút hồ sơ
- **Trả kết quả:** Trả kết quả cho công dân (trạng thái 9)
- **Xem chi tiết hồ sơ:**
  - Thông tin công dân
  - Thông tin TTHC
  - Dữ liệu form đã điền
  - Tài liệu đã nộp
  - Lịch sử xử lý
  - Ghi chú, ý kiến xử lý
  - File kết quả
- **In giấy xác nhận:** In giấy xác nhận tiếp nhận hồ sơ
- **In giấy chuyển:** In giấy chuyển hồ sơ cho cán bộ thụ lý

#### 2.3. Quản lý lịch hẹn
- **Danh sách lịch hẹn:** Xem tất cả lịch hẹn
- **Lịch hẹn hôm nay:** Xem lịch hẹn trong ngày
- **Check-in lịch hẹn:**
  - Quét mã QR để check-in
  - Cập nhật trạng thái lịch hẹn
  - Tự động tạo hồ sơ xử lý khi check-in thành công
  - Gán số thứ tự và quầy làm việc
- **Gửi thông báo nhắc nhở:** Gửi email nhắc nhở công dân trước ngày hẹn
- **Quản lý quầy làm việc:** Xem và quản lý các quầy làm việc

#### 2.4. Gửi email
- **Gửi email cho công dân:** Gửi email thông báo về tình trạng hồ sơ
- **Nhận email phản hồi:** Nhận và xử lý email phản hồi từ công dân
- **Lịch sử email:** Xem lịch sử gửi/nhận email

---

### 3. 📝 CÁN BỘ THỤ LÝ

#### 3.1. Dashboard
- **Thống kê hồ sơ được phân công:**
  - Hồ sơ đang xử lý
  - Hồ sơ chờ phê duyệt
  - Hồ sơ đã hoàn thành

#### 3.2. Quản lý hồ sơ được phân công
- **Danh sách hồ sơ:** Xem các hồ sơ được phân công cho mình
- **Xử lý hồ sơ:**
  - Xem chi tiết hồ sơ
  - Xem tài liệu đã nộp
  - Xem dữ liệu form
- **Thêm ý kiến xử lý:**
  - Nhập ý kiến xử lý
  - Upload file ý kiến (PDF, DOCX)
  - Lưu ý kiến xử lý
- **Yêu cầu bổ sung:**
  - Yêu cầu công dân bổ sung tài liệu
  - Gửi thông báo email tự động
  - Cập nhật trạng thái hồ sơ (trạng thái 4)
- **Yêu cầu xử lý lại:** Yêu cầu cán bộ một cửa xử lý lại (nếu có sai sót)
- **Kết quả xử lý:**
  - Nhập kết quả xử lý
  - Upload file kết quả (PDF, DOCX, JPG, PNG)
  - Chuyển đổi ý kiến thành kết quả
  - Xóa file kết quả (nếu cần)
- **Chuyển lãnh đạo phê duyệt:**
  - Chuyển hồ sơ lên lãnh đạo
  - Kèm theo ý kiến xử lý và file kết quả
  - In giấy chuyển lãnh đạo
- **Ký số file:** Ký số các file kết quả (nếu có tích hợp)

---

### 4. 👨‍💼 LÃNH ĐẠO

#### 4.1. Dashboard
- **Thống kê tổng quan:**
  - Tổng số hồ sơ
  - Hồ sơ chờ phê duyệt
  - Hồ sơ đã phê duyệt
  - Biểu đồ thống kê

#### 4.2. Phê duyệt hồ sơ
- **Danh sách hồ sơ chờ phê duyệt:** Xem các hồ sơ đã được chuyển lên
- **Xem chi tiết hồ sơ:**
  - Thông tin công dân
  - Thông tin TTHC
  - Tài liệu đã nộp
  - Ý kiến xử lý của cán bộ thụ lý
  - File kết quả xử lý
- **Phê duyệt hồ sơ:**
  - Phê duyệt hồ sơ
  - Thêm ý kiến phê duyệt
  - Cập nhật file kết quả (nếu cần)
  - Tự động chuyển về cán bộ một cửa để trả kết quả
- **In giấy phê duyệt:** In giấy xác nhận phê duyệt hồ sơ
- **Từ chối phê duyệt:** Yêu cầu xử lý lại (nếu không đạt)

#### 4.3. Xem báo cáo
- **Báo cáo thống kê:** Xem các báo cáo thống kê hồ sơ
- **Xuất báo cáo:** Xuất báo cáo ra file Excel

---

### 5. 🔧 QUẢN TRỊ VIÊN (ADMIN)

#### 5.1. Dashboard
- **Thống kê tổng quan:**
  - Tổng số hồ sơ
  - Hồ sơ mới hôm nay
  - Tổng số công dân
  - Tổng số lịch hẹn
  - Lịch hẹn hôm nay
  - Tổng số TTHC
- **Biểu đồ:**
  - Biểu đồ hồ sơ theo tháng (12 tháng gần nhất)
  - Biểu đồ hồ sơ theo trạng thái
  - Biểu đồ lịch hẹn theo ngày
  - Biểu đồ doanh thu theo tháng
- **Hồ sơ mới nhất:** Danh sách 10 hồ sơ mới nhất
- **Lịch hẹn sắp tới:** Danh sách lịch hẹn sắp tới

#### 5.2. Quản lý người dùng

##### 5.2.1. Quản lý công dân
- **Danh sách công dân:** Xem tất cả công dân đã đăng ký
- **Tạo công dân:** Tạo tài khoản công dân mới
- **Xem chi tiết:** Xem thông tin chi tiết công dân
- **Chỉnh sửa:** Cập nhật thông tin công dân
- **Xóa:** Xóa tài khoản công dân

##### 5.2.2. Quản lý cán bộ
- **Danh sách cán bộ:** Xem tất cả cán bộ (một cửa, thụ lý)
- **Tạo cán bộ:** Tạo tài khoản cán bộ mới
- **Phân quyền:** Gán vai trò (Cán bộ một cửa, Cán bộ thụ lý)
- **Gán quầy làm việc:** Gán quầy làm việc cho cán bộ một cửa
- **Chỉnh sửa:** Cập nhật thông tin cán bộ
- **Xóa:** Xóa tài khoản cán bộ

#### 5.3. Quản lý thủ tục hành chính (TTHC)

##### 5.3.1. Quản lý TTHC
- **Danh sách TTHC:** Xem tất cả thủ tục hành chính
- **Tạo TTHC:** Tạo thủ tục hành chính mới
  - Thông tin cơ bản (tên, mô tả)
  - Lĩnh vực
  - Đối tượng thực hiện
  - Cách thức thực hiện
  - Thời hạn giải quyết
  - Lệ phí
- **Chỉnh sửa TTHC:** Cập nhật thông tin TTHC
- **Xóa TTHC:** Xóa thủ tục hành chính

##### 5.3.2. Quản lý lĩnh vực
- **Danh sách lĩnh vực:** Xem tất cả lĩnh vực
- **Tạo lĩnh vực:** Tạo lĩnh vực mới
- **Chỉnh sửa:** Cập nhật thông tin lĩnh vực
- **Xóa:** Xóa lĩnh vực

##### 5.3.3. Cấu hình form
- **Cấu hình form trực tuyến:** Cấu hình form động cho từng TTHC
- **Thành phần hồ sơ:** Quản lý thành phần hồ sơ và giấy tờ yêu cầu
- **Lệ phí:** Quản lý lệ phí cho từng TTHC

#### 5.4. Quản lý hồ sơ
- **Xem tất cả hồ sơ:** Xem và quản lý tất cả hồ sơ trong hệ thống
- **Lọc và tìm kiếm:** Lọc theo trạng thái, ngày, TTHC, công dân
- **Xem chi tiết:** Xem chi tiết bất kỳ hồ sơ nào
- **Cập nhật trạng thái:** Cập nhật trạng thái hồ sơ thủ công (nếu cần)
- **Gửi email:** Gửi email thông báo cho công dân

#### 5.5. Quản lý lịch hẹn
- **Xem tất cả lịch hẹn:** Xem và quản lý tất cả lịch hẹn
- **Cập nhật trạng thái:** Cập nhật trạng thái lịch hẹn
- **Gửi thông báo:** Gửi email nhắc nhở

#### 5.6. Quản lý thanh toán
- **Lịch sử thanh toán:** Xem tất cả giao dịch thanh toán
- **Lọc và tìm kiếm:** Lọc theo ngày, trạng thái, công dân
- **Xuất Excel:** Xuất lịch sử thanh toán ra file Excel
- **Báo cáo doanh thu:**
  - Doanh thu hôm nay
  - Doanh thu tháng này
  - Doanh thu năm nay
  - Biểu đồ doanh thu theo ngày (30 ngày gần nhất)
  - Biểu đồ doanh thu theo tháng (12 tháng gần nhất)
- **Xuất báo cáo:** Xuất báo cáo doanh thu ra file Excel

#### 5.7. Cấu hình hệ thống
- **Quản lý quầy làm việc:** Tạo, chỉnh sửa, xóa quầy làm việc
- **Quản lý FAQ:** Quản lý câu hỏi thường gặp
- **Quản lý thông báo:** Quản lý thông báo công khai
- **Cấu hình email:** Cấu hình SMTP
- **Cấu hình VNPay:** Cấu hình thông tin thanh toán

#### 5.8. Cache và Performance
- **Quản lý cache Redis:** Xem và xóa cache
- **Tối ưu hiệu suất:** Sử dụng Redis để cache dữ liệu

---

## 🔄 Quy trình xử lý hồ sơ

### Quy trình chuẩn:

1. **Công dân nộp hồ sơ trực tuyến** (Trạng thái 1: Chờ tiếp nhận)
   - Điền form, upload tài liệu, thanh toán lệ phí

2. **Cán bộ một cửa tiếp nhận** (Trạng thái 2: Đã tiếp nhận)
   - Kiểm tra hồ sơ, tính ngày hẹn trả

3. **Cán bộ một cửa chuyển thụ lý** (Trạng thái 3: Đang xử lý)
   - Phân công cho cán bộ thụ lý cụ thể

4. **Cán bộ thụ lý xử lý** (Trạng thái 3: Đang xử lý)
   - Xử lý hồ sơ, thêm ý kiến, upload file kết quả
   - Nếu thiếu tài liệu → Yêu cầu bổ sung (Trạng thái 4)
   - Công dân bổ sung → Quay lại bước 3

5. **Cán bộ thụ lý chuyển lãnh đạo** (Trạng thái 5: Chờ phê duyệt)
   - Chuyển hồ sơ lên lãnh đạo phê duyệt

6. **Lãnh đạo phê duyệt** (Trạng thái 8: Đã xử lý xong)
   - Phê duyệt hoặc yêu cầu xử lý lại

7. **Cán bộ một cửa trả kết quả** (Trạng thái 9: Đã trả kết quả)
   - Trả kết quả cho công dân

### Quy trình nhận trực tiếp:

1. **Công dân đặt lịch hẹn** → Nhận mã QR
2. **Check-in tại quầy** → Tự động tạo hồ sơ (Trạng thái 11: Nhận trực tiếp)
3. **Cán bộ một cửa xác nhận hoàn thành** → Chuyển sang quy trình chuẩn

---

## 📊 Tính năng nổi bật

### 1. Form động (Dynamic Form)
- Cấu hình form trực tuyến linh hoạt cho từng TTHC
- Hỗ trợ nhiều loại input: text, number, date, select, checkbox, radio, file upload
- Validation tự động

### 2. Thanh toán trực tuyến
- Tích hợp VNPay Gateway
- Thanh toán an toàn, bảo mật
- Lưu lịch sử thanh toán
- Xuất hóa đơn

### 3. Quản lý lịch hẹn thông minh
- Đặt lịch hẹn trực tuyến
- Check-in bằng QR code
- Tự động gán số thứ tự và quầy
- Gửi email nhắc nhở tự động

### 4. Thông báo real-time
- Thông báo khi có cập nhật hồ sơ
- Email tự động cho công dân
- Thông báo trong hệ thống

### 5. Đánh giá dịch vụ
- Công dân đánh giá sau khi hoàn thành
- Xem đánh giá công khai
- Cải thiện chất lượng dịch vụ

### 6. Tra cứu công khai
- Tra cứu hồ sơ không cần đăng nhập
- Bằng mã hồ sơ và số CCCD

### 7. Trợ lý ảo (Chatbot)
- Hỗ trợ công dân 24/7
- Trả lời câu hỏi thường gặp

### 8. Báo cáo và thống kê
- Dashboard với biểu đồ trực quan
- Báo cáo doanh thu
- Xuất Excel
- Thống kê theo nhiều tiêu chí

### 9. Cache và Performance
- Sử dụng Redis để cache
- Tăng tốc độ tải trang
- Tối ưu database queries

### 10. Email tự động
- Gửi OTP đăng ký/đổi mật khẩu
- Thông báo cập nhật hồ sơ
- Nhắc nhở lịch hẹn
- Nhận và xử lý email phản hồi

---

## 📁 Cấu trúc dự án

```
do-an-tot-nghiep/
├── app/
│   ├── Http/
│   │   ├── Controllers/      # Các controller xử lý logic
│   │   └── Middleware/       # Middleware xử lý quyền truy cập
│   ├── Models/              # Các model Eloquent
│   ├── Mail/                # Email templates
│   ├── Services/            # Services (Redis, Cache)
│   └── Exports/             # Export Excel
├── database/
│   ├── migrations/          # Database migrations
│   └── seeders/             # Database seeders
├── resources/
│   └── views/               # Blade templates
│       ├── pages/           # Trang công khai
│       └── admin/           # Trang quản trị
├── routes/
│   └── web.php              # Định nghĩa routes
├── public/                  # Files công khai
└── config/                  # Cấu hình
```

---

## 🚀 Cài đặt và chạy dự án

### Yêu cầu hệ thống:
- PHP >= 8.2
- MySQL >= 5.7
- Redis
- Composer
- Node.js & NPM

## 👤 Tài khoản mặc định

Bạn có thể đăng nhập với các tài khoản cán bộ như sao:

- **Quản trị viên:** admin@gmail.com / Phamtrungnghia123@
- **Cán bộ một cửa:** canbo1@gmail.com / Phamtrungnghia123@
- **Cán bộ thụ lý:** canbo2@gmail.com / Phamtrungnghia123@
- **Lãnh đạo:** lanhdao@gmail.com / Phamtrungnghia123@
- **Kios:** kiosk@gmail.com / Phamtrungnghia123@

---

## 📝 License

Dự án này được phát triển cho mục đích học tập và nghiên cứu.

---

## 👨‍💻 Tác giả

Sinh viên: Phạm Trung Nghĩa  
**Trường:** Đại học Công nghiệp TP.HCM  
**Năm:** 2024-2025

---

## 📞 Liên hệ

Nếu có thắc mắc hoặc cần hỗ trợ, vui lòng liên hệ:

- **Email:** Phamtrungnghia15082003@gmail.com
- **Website:** [https://ewardabc.online/](https://ewardabc.online/)

---

## 🙏 Lời cảm ơn

Cảm ơn Đại học Công nghiệp TP.HCM và Ủy ban nhân dân Phường ABC đã tạo điều kiện để phát triển dự án này.

---
