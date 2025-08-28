
# ระบบจัดการสินค้า (Product Management System)

โปรเจ็คนี้เป็นเว็บแอปพลิเคชันที่พัฒนาด้วย Next.js สำหรับการจัดการสินค้า (CRUD) พร้อม API และเอกสาร Swagger UI

## ฟีเจอร์หลัก

- จัดการสินค้า: เพิ่ม, แก้ไข, ลบ, ค้นหา, และดูรายการสินค้า
- ระบบค้นหาและแบ่งหน้า (Search & Pagination)
- RESTful API สำหรับสินค้า (GET, POST, PUT, DELETE)
- เอกสาร API อัตโนมัติด้วย Swagger UI
- ตัวอย่างข้อมูลสินค้า (mock data)

## โครงสร้างโปรเจ็ค

- `/pages/products.js` : หน้าเว็บสำหรับจัดการสินค้า
- `/components/ProductManager.js` : คอมโพเนนต์หลักสำหรับฟีเจอร์ CRUD
- `/pages/api/products/` : API สำหรับจัดการสินค้า (RESTful)
- `/pages/api-docs.js` : หน้าแสดงเอกสาร API (Swagger UI)
- `/lib/swagger.js` : กำหนดสเปค Swagger
- `/data/products.js` : ตัวอย่างข้อมูลสินค้า (mock data)

## วิธีใช้งาน

1. ติดตั้ง dependencies
	```
	npm install
	```
2. เริ่มเซิร์ฟเวอร์
	```
	npm run dev
	```
3. เปิดใช้งานผ่านเบราว์เซอร์
	- หน้าเว็บจัดการสินค้า: [http://localhost:3000/products](http://localhost:3000/products)
	- เอกสาร API (Swagger): [http://localhost:3000/api-docs](http://localhost:3000/api-docs)

## ตัวอย่าง Endpoint API

- `GET /api/products` : ดึงรายการสินค้า (รองรับค้นหาและแบ่งหน้า)
- `POST /api/products` : เพิ่มสินค้าใหม่
- `GET /api/products/[id]` : ดูข้อมูลสินค้ารายตัว
- `PUT /api/products/[id]` : แก้ไขข้อมูลสินค้า
- `DELETE /api/products/[id]` : ลบสินค้า

## เทคโนโลยีที่ใช้

- Next.js, React
- Swagger UI, swagger-jsdoc

---
พัฒนาเพื่อการเรียนรู้และทดลองใช้งานเท่านั้น
