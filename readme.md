# 🏀 Sports Borrowing System (ระบบยืม-คืนอุปกรณ์กีฬา)

ระบบบริหารจัดการการยืมและคืนอุปกรณ์กีฬาสำหรับบุคลากรและนักศึกษา ออกแบบมาให้ใช้งานง่าย รวดเร็ว และมีความปลอดภัยสูง

## 🛠 Tech Stack
* **Frontend:** HTML5, Tailwind CSS, jQuery, AJAX, jQuery-Confirm
* **Backend:** PHP (PDO - ป้องกัน SQL Injection อย่างเข้มงวด)
* **Database:** MySQL
* **Architecture:** Clean & Secure Structure

## 🚀 วิธีการรันโปรเจกต์ด้วย Docker (Development)

เพื่อให้มั่นใจว่าสภาพแวดล้อมการทำงานตรงกันทุกคน เราจะใช้ Docker ในการรันระบบครับ

1. Clone โปรเจกต์นี้ลงเครื่อง:
   `git clone <repository_url>`
2. เข้าไปที่โฟลเดอร์โปรเจกต์:
   `cd sports-borrowing-system`
3. รัน Docker Compose:
   `docker-compose up -d`
4. เข้าใช้งานระบบผ่านเบราว์เซอร์ที่: `http://localhost:8080` (หรือพอร์ตที่กำหนดไว้)