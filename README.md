# Simple Flask Auth App
A simple web app with user registration and login using Flask, MySQL, and bcrypt password hashing.


## Setup
1. Tạo và kích hoạt Python virtual environment (khuyến nghị):
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```
2. Cài đặt các thư viện cần thiết:
   ```bash
   pip install -r requirements.txt
   ```
2. Tạo database MySQL:
   ```sql
   CREATE DATABASE flask_auth;
   USE flask_auth;
   CREATE TABLE users (
     id INT AUTO_INCREMENT PRIMARY KEY,
     username VARCHAR(100) UNIQUE NOT NULL,
     password VARCHAR(255) NOT NULL
   );
   ```
3. Cấu hình thông tin kết nối MySQL trong file `app.py`.
4. Chạy ứng dụng:
   ```bash
   python app.py
   ```

## Lưu ý
- Đây là ví dụ đơn giản, chưa có xác thực nâng cao hay xác thực email.
- Không dùng cho môi trường production.
