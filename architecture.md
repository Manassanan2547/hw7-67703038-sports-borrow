# 🏗 System Architecture

## 📂 โครงสร้างโฟลเดอร์ (Folder Structure)

```text
sports-borrowing-system/
├── config/             # ตั้งค่า Database และ Environment Variables
│   └── database.php    # ไฟล์เชื่อมต่อ PDO
├── src/                # Backend API (PHP)
│   ├── auth/           # จัดการ Login/Logout
│   ├── equipment/      # CRUD อุปกรณ์
│   └── transaction/    # จัดการการยืม-คืน
├── public/             # Frontend Files (เข้าถึงได้จาก Browser)
│   ├── assets/         # CSS (Tailwind), JS, Images
│   │   ├── css/
│   │   └── js/         # โค้ด AJAX สำหรับยิง API
│   ├── index.php       # หน้า Login
│   └── dashboard.php   # หน้าหลักหลัง Login
├── docs/               # เอกสารโปรเจกต์ (MD files)
└── docker-compose.yml  # ไฟล์ตั้งค่า Docker