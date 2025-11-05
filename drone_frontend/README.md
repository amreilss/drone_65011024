# 🚀 Drone Frontend

**Drone Frontend** คือเว็บแอปต้นแบบที่พัฒนาด้วย **HTML, CSS, และ JavaScript**  
เพื่อใช้แสดงผลและจัดการข้อมูลจากระบบ **Drone Monitoring System**  
เชื่อมต่อกับ API จาก Backend (Assignment #1) ที่พัฒนาไว้ก่อนหน้านี้

Frontend นี้ออกแบบให้ **ใช้งานง่าย สวยงาม และ Responsive**  
รองรับการแสดงผลทั้งบน Desktop และ Mobile  

---

## 🌐 Live Pages

คุณสามารถเข้าใช้งานหน้าเว็บแต่ละส่วนได้ที่ลิงก์ด้านล่างนี้:

- ⚙️ **Drone Configuration**  
  แสดงข้อมูลของโดรน เช่น Drone ID, Drone Name, Light, Country, Weight  
  🔗 [https://amreilss.github.io/config](https://amreilss.github.io/config)

- 🌡️ **Temperature Form**  
  กรอกข้อมูลอุณหภูมิ (Celsius) และส่งเข้าสู่ระบบบันทึก Log  
  🔗 [https://amreilss.github.io/temperature](https://amreilss.github.io/temperature)

- 📜 **View Logs**  
  แสดงตาราง Log ของโดรน เรียงตามเวลา (ล่าสุดก่อน)  
  🔗 [https://amreilss.github.io/logs](https://amreilss.github.io/logs)

---

## 🧩 Project Structure
drone_frontend/
│
├── assets/ # รูปภาพและไฟล์ประกอบ (เช่น drone_condition.png)
├── css/ # ไฟล์สไตล์ (CSS)
├── js/ # สคริปต์หลัก (JavaScript)
│ ├── main.js # ควบคุมการเปลี่ยนหน้า (Navbar + Routing)
│ ├── config.js # ดึงข้อมูล Drone Config
│ ├── temperature.js # ส่งข้อมูล Temperature Log
│ └── logs.js # แสดงตาราง Log
│
├── index.html # หน้าเริ่มต้น (View Config)
├── temperature-form.html # หน้า Temperature Form
├── view-logs.html # หน้า View Logs
├── .env.local # เก็บ environment variables
└── README.md


--------------------------------------------------------------------

## ⚙️ Environment Variables (.env.local)

ระบบนี้จะดึงค่าจากไฟล์ `.env.local`  
เพื่อใช้แทนค่าคงที่ เช่น Drone ID, ชื่อโดรน และ API Base URL

VITE_API_BASE=https://drone-backend-uj55.onrender.com
VITE_DRONE_ID=65011024
VITE_DRONE_NAME=Sasiwimol
VITE_COUNTRY=Thailand
⚠️ หมายเหตุ: ห้ามใส่เลข Drone ID หรือชื่อ Drone ตรงในโค้ดโดยตรง
ต้องเรียกใช้ผ่าน process.env หรือ import ค่าในไฟล์ JS

--------------------------------------------------------------------

## Features
หน้าที่	การทำงานหลัก	Endpoint ที่ใช้
View Config	แสดงข้อมูลการตั้งค่าโดรน เช่น Drone ID, Name, Light, Country, Weight	GET /configs/{droneId}
Temperature Log Form	กรอกค่าอุณหภูมิและส่งข้อมูลไปบันทึกในระบบ	POST /logs
View Logs	แสดงรายการ Log ล่าสุด 12 รายการในรูปแบบตาราง	GET /logs/{droneId}

--------------------------------------------------------------------

## API Backend ที่เชื่อมต่อ

Backend Server จาก Assignment #1
🔗 https://drone-backend-uj55.onrender.com

--------------------------------------------------------------------

## Deployment

โปรเจกต์นี้ Deploy ด้วย GitHub Pages
โดยตั้งค่าให้ใช้ Branch main และ Root Directory /

🔹 Repository: https://github.com/amreilss/drone_frontend

🔹 Hosting: GitHub Pages
 (Free Hosting)

 --------------------------------------------------------------------

 ## วิธี Deploy บน GitHub Pages

1️⃣ Push ขึ้น GitHub
    git add .
    git commit -m "update: add new UI"
    git push

2️⃣ เปิด GitHub → Settings → Pages
    เลือก Source → Deploy from a branch
    Branch → main
    Folder → / (root)
    กด Save ✅

3️⃣ ระบบจะ deploy อัตโนมัติภายใน ~1 นาที
    ตรวจสอบสถานะได้ที่ลิงก์ GitHub Pages URL ด้านบน
    
--------------------------------------------------------------------

# ผู้พัฒนา
Sasiwimol Kaewmanee
Student ID: 65011024
Section 99 (WIL)