```
dental_clinic/
├── 📄 config.php  - Kết nối database|- Hàm kiểm tra đăng nhập|- Hàm kiểm tra phân quyền|- Hàm chuyển hướng
├── 🔐 login.php  - Form đăng nhập với username/password|Xử lý phân quyền và chuyển hướng
├── 🚪 logout.php  - Hủy session, chuyển về trang đăng nhập
├── 🏠 index.php  - Chuyển hướng đến dashboard theo role
├── 📱 register.php
├── 📦 assets/
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── script.js
├── 👑 admin/                    # CHỈ ADMIN
│   ├── 📊 dashboard.php
│   ├── 👥 users/
│   │   ├── list.php  - Danh sách người dùng, phân trang, tìm kiếm
│   │   ├── add.php  - Thêm người dùng mới (chọn role)
│   │   ├── edit.php  - Sửa thông tin người dùng
│   │   └── delete.php  - Xóa người dùng (có xác nhận)
│   ├── 🏥 services/
│   │   ├── list.php  - Danh sách dịch vụ nha khoa
│   │   ├── add.php  - Thêm dịch vụ mới (tên, mô tả, giá)
│   │   ├── edit.php  - Chỉnh sửa thông tin dịch vụ
│   │   └── delete.php  - Xóa dịch vụ (kiểm tra ràng buộc)
│   └── 📈 reports/
│       ├── overview.php  - Tổng quan: bệnh nhân, doanh thu, lịch hẹn
│       ├── revenue.php  - Doanh thu theo tháng, năm, dịch vụ
│       └── patients.php  - Thống kê bệnh nhân mới, theo độ tuổi
├── 🩺 dentist/                  # ADMIN + BÁC SĨ
│   ├── 📊 dashboard.php
│   ├── 💼 treatments/
│   │   ├── list.php - Danh sách điều trị đã thực hiện
│   │   ├── add.php  - Thêm hồ sơ điều trị sau khi khám
│   │   ├── edit.php  - Cập nhật kết quả điều trị
│   │   └── detail.php  - Chi tiết hồ sơ điều trị + lịch sử
│   ├── 📅 appointments/
│   │   ├── list.php  - Lịch hẹn của nha sĩ (tuần/tháng)
│   │   ├── today.php  - Lịch hẹn trong ngày hiện tại
│   │   └── update.php  - Cập nhật trạng thái: Đã khám/Đang điều trị
│   └── 👥 patients/
│       ├── list.php  - Danh sách bệnh nhân đã điều trị
│       └── detail.php  - Hồ sơ bệnh án chi tiết + lịch sử điều trị
├── 💼 staff/                    # TẤT CẢ NGƯỜI DÙNG
│   ├── 📊 dashboard.php
│   ├── 👥 patients/
│   │   ├── list.php  - Danh sách bệnh nhân (xem tất cả)
│   │   ├── add.php  - Đăng ký bệnh nhân mới
│   │   ├── edit.php  - Cập nhật thông tin liên hệ
│   │   └── search.php  - Tìm kiếm bệnh nhân theo tên/SĐT
│   ├── 📅 appointments/
│   │   ├── list.php - Xem toàn bộ lịch hẹn phòng khám
│   │   ├── add.php  - Đặt lịch hẹn mới (chọn bệnh nhân, dịch vụ, nha sĩ)
│   │   ├── edit.php  - Thay đổi thời gian lịch hẹn
│   │   └── cancel.php  - Hủy lịch hẹn (có lý do)
│   └── 🏥 services/
│       └── list.php  - Xem danh sách dịch vụ (chỉ xem)
└── 🔧 includes/
    ├── header.php|  - Giao diện chung - Hiển thị thông tin user
    ├── footer.php|  - Menu navigation theo role
    ├── auth.php  - Kiểm tra quyền truy cập module|- Xử lý phân quyền|- Bảo vệ các trang theo role
    └── functions.php  - CÁC HÀM TIỆN ÍCH DÙNG CHUNG CHO HỆ THỐNG
```
#CHỨC NĂNG CHI TIẾT THEO MODULE
```
# Quản lý Bệnh nhân
- Thêm: Họ tên, SĐT, ngày sinh, giới tính, địa chỉ
- Sửa: Cập nhật thông tin liên hệ
- Xem: Danh sách, tìm kiếm, chi tiết
- Xóa: Chỉ admin (có kiểm tra ràng buộc)

# Quản lý Lịch hẹn
- Đặt lịch: Chọn bệnh nhân, dịch vụ, bác sĩ, thời gian
- Xem lịch: Theo ngày/tuần, theo bác sĩ
- Cập nhật: Trạng thái (Đặt lịch/Đã khám/Hủy)
- Hủy lịch: Ghi lý do, thông báo

# Quản lý Dịch vụ
- Danh mục: Tên dịch vụ, mô tả, giá tiền
- Thống kê: Dịch vụ phổ biến, doanh thu
- Ràng buộc: Không xóa dịch vụ đã sử dụng

# Quản lý Điều trị
- Hồ sơ: Bệnh nhân, dịch vụ, bác sĩ, ngày điều trị
- Chi tiết: Triệu chứng, chẩn đoán, điều trị, kết quả
- Lịch sử: Toàn bộ quá trình điều trị của bệnh nhân
```
```
-- Tạo database
CREATE DATABASE dental_clinic;
USE dental_clinic;

-- Bảng người dùng với phân quyền
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    password VARCHAR(50) NOT NULL,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(100),
    phone VARCHAR(15),
    role ENUM('admin', 'dentist', 'staff') NOT NULL,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Bảng bệnh nhân
CREATE TABLE patients (
    id INT AUTO_INCREMENT PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    phone VARCHAR(15),
    email VARCHAR(100),
    date_of_birth DATE,
    gender ENUM('Male', 'Female', 'Other'),
    status ENUM('active', 'inactive') DEFAULT 'active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Bảng dịch vụ
CREATE TABLE services (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    price DECIMAL(10,2),
    duration INT, -- Thời gian thực hiện (phút)
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Bảng lịch hẹn
CREATE TABLE appointments (
    id INT AUTO_INCREMENT PRIMARY KEY,
    patient_id INT,
    service_id INT,
    dentist_id INT, -- Bác sĩ phụ trách
    appointment_date DATE,
    appointment_time TIME,
    status ENUM('Scheduled', 'Completed', 'Cancelled') DEFAULT 'Scheduled',
    notes TEXT,
    created_by INT, -- Người tạo lịch hẹn
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (patient_id) REFERENCES patients(id),
    FOREIGN KEY (service_id) REFERENCES services(id),
    FOREIGN KEY (dentist_id) REFERENCES users(id),
    FOREIGN KEY (created_by) REFERENCES users(id)
);

-- Bảng hồ sơ điều trị
CREATE TABLE treatments (
    id INT AUTO_INCREMENT PRIMARY KEY,
    patient_id INT,
    service_id INT,
    dentist_id INT, -- Bác sĩ điều trị
    treatment_date DATE,
    description TEXT,
    diagnosis TEXT, -- Chẩn đoán
    procedure TEXT, -- Quy trình điều trị
    cost DECIMAL(10,2), -- Chi phí điều trị (có thể khác giá dịch vụ)
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (patient_id) REFERENCES patients(id),
    FOREIGN KEY (service_id) REFERENCES services(id),
    FOREIGN KEY (dentist_id) REFERENCES users(id)
);

-- Bảng thanh toán đơn giản (TÙY CHỌN - có thể bỏ qua)
CREATE TABLE payments (
    id INT AUTO_INCREMENT PRIMARY KEY,
    patient_id INT,
    treatment_id INT,
    amount DECIMAL(10,2),
    payment_date DATE,
    payment_method ENUM('cash', 'transfer', 'card') DEFAULT 'cash',
    status ENUM('pending', 'completed', 'cancelled') DEFAULT 'completed',
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (patient_id) REFERENCES patients(id),
    FOREIGN KEY (treatment_id) REFERENCES treatments(id)
);
```
```
-- Thêm người dùng mẫu
INSERT INTO users (username, password, full_name, email, phone, role) VALUES
('admin', '123456', 'Quản Trị Viên', 'admin@nhakhoa.com', '0911111111', 'admin'),
('bacsi1', '123456', 'Bác Sĩ Nguyễn Văn A', 'bacsi1@nhakhoa.com', '0922222222', 'dentist'),
('bacsi2', '123456', 'Bác Sĩ Trần Thị B', 'bacsi2@nhakhoa.com', '0933333333', 'dentist'),
('nhanvien1', '123456', 'Nhân Viên Lễ Tân', 'nhanvien1@nhakhoa.com', '0944444444', 'staff');

-- Thêm dịch vụ mẫu
INSERT INTO services (name, description, price, duration) VALUES
('Khám tổng quát', 'Khám răng miệng tổng quát và tư vấn', 200000, 30),
('Lấy cao răng', 'Lấy cao răng và đánh bóng', 300000, 45),
('Trám răng thẩm mỹ', 'Trám răng sâu bằng composite', 400000, 60),
('Nhổ răng khôn', 'Nhổ răng khôn hàm dưới', 800000, 90),
('Tẩy trắng răng', 'Tẩy trắng răng công nghệ Laser', 1500000, 120);

-- Thêm bệnh nhân mẫu
INSERT INTO patients (full_name, phone, email, date_of_birth, gender) VALUES
('Nguyễn Văn An', '0912345678', 'an.nguyen@email.com', '1990-05-15', 'Male'),
('Trần Thị Bình', '0923456789', 'binh.tran@email.com', '1985-08-20', 'Female'),
('Lê Văn Cường', '0934567890', 'cuong.le@email.com', '1992-12-10', 'Male'),
('Phạm Thị Dung', '0945678901', 'dung.pham@email.com', '1988-03-25', 'Female'),
('Hoàng Văn Em', '0956789012', 'em.hoang@email.com', '1995-07-30', 'Male');

-- Thêm lịch hẹn mẫu (cả quá khứ và tương lai)
INSERT INTO appointments (patient_id, service_id, dentist_id, appointment_date, appointment_time, status, created_by) VALUES
(1, 1, 2, CURDATE(), '09:00:00', 'Completed', 4),
(2, 2, 3, CURDATE(), '10:30:00', 'Completed', 4),
(3, 1, 2, DATE_ADD(CURDATE(), INTERVAL 1 DAY), '14:00:00', 'Scheduled', 4),
(4, 3, 3, DATE_ADD(CURDATE(), INTERVAL 2 DAY), '11:00:00', 'Scheduled', 4),
(5, 2, 2, DATE_ADD(CURDATE(), INTERVAL 1 DAY), '16:00:00', 'Scheduled', 4);

-- Thêm điều trị mẫu
INSERT INTO treatments (patient_id, service_id, dentist_id, treatment_date, description, diagnosis, procedure, cost) VALUES
(1, 1, 2, CURDATE(), 'Khám tổng quát răng miệng', 'Sâu răng hàm nhỏ, viêm nướu nhẹ', 'Khám tổng quát, tư vấn vệ sinh răng miệng', 200000),
(2, 2, 3, CURDATE(), 'Lấy cao răng toàn hàm', 'Cao răng nhiều, hôi miệng', 'Lấy cao răng siêu âm, đánh bóng', 300000),
(1, 3, 2, DATE_ADD(CURDATE(), INTERVAL 7 DAY), 'Trám răng sâu', 'Sâu răng hàm số 6', 'Trám composite thẩm mỹ', 400000);

-- Thêm thanh toán mẫu (TÙY CHỌN)
INSERT INTO payments (patient_id, treatment_id, amount, payment_date, payment_method) VALUES
(1, 1, 200000, CURDATE(), 'cash'),
(2, 2, 300000, CURDATE(), 'transfer'),
(1, 3, 400000, DATE_ADD(CURDATE(), INTERVAL 7 DAY), 'card');
```
