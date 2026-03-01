### 📄 3. `task.md` (Project Checklist)

```markdown
# ✅ Project Tasks & Roadmap

เราจะแบ่งการพัฒนาออกเป็น Phase เพื่อให้ง่ายต่อการติดตามและส่งมอบงาน

## Phase 1: Database & Login System (Current)
- [ ] สร้างไฟล์ `docker-compose.yml` และรัน MySQL + PHP Apache
- [ ] รัน SQL Script สร้างตาราง `users`, `equipments`, `borrow_transactions`
- [ ] สร้างไฟล์ `config/database.php` (ใช้ PDO + Try/Catch)
- [ ] สร้างหน้า UI Login (`public/index.php`) ด้วย Tailwind CSS
- [ ] เขียน AJAX ส่งข้อมูล Login จาก Frontend ไป Backend
- [ ] เขียน PHP (`src/auth/login.php`) ตรวจสอบ Username/Password (Hashed)
- [ ] ติดตั้ง jQuery-Confirm เพื่อ Alert ผลการ Login (Success/Error)

## Phase 2: Dashboard & Frontend Layout
- [ ] สร้าง Layout หลัก (Sidebar, Navbar) สำหรับ Dashboard
- [ ] แยกสิทธิ์การมองเห็นเมนูระหว่าง Admin และ User ปกติ
- [ ] ดึงข้อมูลสถิติเบื้องต้นมาแสดง (จำนวนอุปกรณ์ว่าง, รายการยืมของฉัน)

## Phase 3: Equipment Management (CRUD) - Admin Only
- [ ] UI หน้าจัดการอุปกรณ์ (Datatable)
- [ ] AJAX + PHP สำหรับ Create (เพิ่มอุปกรณ์)
- [ ] AJAX + PHP สำหรับ Read (ดึงข้อมูลแสดงผล)
- [ ] AJAX + PHP สำหรับ Update (แก้ไขข้อมูล/จำนวน)
- [ ] AJAX + PHP สำหรับ Delete (ลบอุปกรณ์ พร้อมใช้ jQuery-Confirm ยืนยัน)

## Phase 4: Borrow / Return System
- [ ] UI หน้าให้ User เลือกยืมอุปกรณ์
- [ ] Logic ตัดสต็อก `available_qty` เมื่อยืมสำเร็จ
- [ ] UI คืนอุปกรณ์ (อัปเดตสถานะและคืนสต็อก)
📄 4. CONTRIBUTING.md (Coding Standards & Git Rules)
Markdown
# 🤝 Contributing Guidelines

เพื่อความเป็นระเบียบและง่ายต่อการทำงานร่วมกัน กรุณาปฏิบัติตามกฎเหล่านี้

## 📝 Naming Conventions (การตั้งชื่อ)

* **Database Tables & Columns:** ใช้ `snake_case` (เช่น `borrow_transactions`, `user_id`)
* **PHP Variables & Functions:** ใช้ `camelCase` (เช่น `$userData`, `checkLogin()`)
* **File Names:** * ไฟล์ PHP ทั่วไปและ View: ใช้ `snake_case.php` (เช่น `login_process.php`)
    * ไฟล์ Class (ถ้ามี): ใช้ `PascalCase.php` (เช่น `DatabaseConnector.php`)
* **CSS Classes (Tailwind):** ตามมาตรฐานของ Tailwind

## 🌳 Git Commit Messages

รูปแบบการ Commit ต้องระบุประเภทของงานที่ทำ เพื่อให้ Git History อ่านง่าย:

* `feat: <อธิบายฟีเจอร์ใหม่>` (เช่น `feat: เพิ่มระบบ Login ด้วย AJAX`)
* `fix: <อธิบายบั๊กที่แก้>` (เช่น `fix: แก้ไขปัญหา SQL Injection ในหน้าค้นหา`)
* `docs: <อธิบายเอกสารที่แก้>` (เช่น `docs: อัปเดต readme สเปคโปรเจกต์`)
* `style: <เรื่องความสวยงาม/UI>` (เช่น `style: ปรับปุ่มในหน้า Dashboard ให้เป็นสีหลัก`)
* `refactor: <การปรับโครงสร้างโค้ดโดยไม่เปลี่ยนฟีเจอร์>` (เช่น `refactor: แยกไฟล์เชื่อมต่อ PDO ออกจากไฟล์หลัก`)

**ข้อควรระวัง:** * ห้ามเขียนโค้ด SQL ต่อตรงใน Query String โดยไม่ใช้ `prepare()` และ `execute()` เด็ดขาด!
* ทุก Response จาก Backend ควรคืนค่าเป็น JSON Format เสมอ