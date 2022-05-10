> > Register Vaccines = ผู้ใช้สามารถลงทะเบียนรับวัคซีน covid-19 ได้
## User Flow
<img width="1112" alt="Screen Shot 2565-01-23 at 21 58 38"  src="https://user-images.githubusercontent.com/56312673/167572861-26a9d757-c33b-470e-a2e1-c94a20f10f8c.PNG" >

1. เมื่อ User เข้าใช้งานเว็บก็จะพบกับหน้า Main
2. Click ปุ่มลงทะเบียนจองคิว จากหน้า Main จากนั้นจะเข้าสู่หน้าลงทะเบียนรับวัคซีน
3. พิมพ์ข้อมูลที่ใช้สำหรับการลงทะเบียนลงไป
4. Click ปุ่มทำรายการ เพื่อลงทะเบียนรับวัคซีน covid-19 จากนั้นจะเข้าสู่หน้าตรวจสอบความถูกต้องของข้อมูล
5. Click ยอมรับเงื่อนไข และกดปุ่มยืนยัน จากนั้นจะทำการบันทึกข้อมูลที่ทำการลงทะเบียน และแสดงหน้าทำรายการสำเร็จ

## การออกแบบการพัฒนา
<img width="1112" alt="Screen Shot 2565-01-23 at 21 58 38"  src="https://user-images.githubusercontent.com/56312673/167594272-f2cde9cd-f92e-4e31-8dd8-649b1fc693f6.PNG" >

1. Frontend ใช้ Next.js ในการพัฒนาโดยมีการรับส่งข้อมูลกับ Backend
2. Backend ใช้ Node.js และ Express ในการสร้าง RESTApi และใช้ Mongoose จัดการ Database
3. Database ใช้ MongoDB เป็นฐานข้อมูล

## แผนการพัฒนา
![task](https://user-images.githubusercontent.com/56312673/167593151-bb03a5a7-b10a-474c-ab0d-808d64ddcda1.PNG)
>ทำงานโดยจะมีการนำ Project management tools เข้ามาใช้งานคือ Jira เพื่อช่วยในการจัดการงานและตรวจสอบ Task การทำงาน

[[View List of Task|https://workwithus.atlassian.net/jira/software/projects/DEV/boards/2]]

## UI Flow
### หน้า Main
![home](https://user-images.githubusercontent.com/56312673/167573210-b538353f-fdbf-4a8e-b753-5c792b01b782.PNG)
### หน้าลงทะเบียน เป็นเพียงบางส่วนเนื่องจากมีข้อมูลจำนวนมาก
![regis](https://user-images.githubusercontent.com/56312673/167573767-05d3b7b1-cf0f-45d4-bb25-90bb5f85dda2.PNG)
### หน้าตรวจสอบความถูกต้องของข้อมูล
![ตรวจ](https://user-images.githubusercontent.com/56312673/167574086-d39b69b4-1bf5-4604-806e-96372f057ef7.PNG)
### หน้าทำรายการสำเร็จ
![สำเร็จ](https://user-images.githubusercontent.com/56312673/167574277-307e5719-7f0b-4f3b-b370-48222cf73785.PNG)

## Acceptance Tests

[[View more Add Review Acceptance Tests|https://docs.google.com/spreadsheets/d/1a7skE21lmYrFYYbcbFR9yzsMBqX4ln2AXZlXsyPKYa4/edit?usp=sharing]]

## Technical

### Frontend
<p align="center">
<img width="600" src="https://user-images.githubusercontent.com/56312673/167586784-6d766962-faaf-44be-8521-96ef3a352a43.PNG">
</p>

1. Design ออกแบบด้วยการใช้ Figma
2. เขียนโค้ดโดยใช้ React โดยเริ่มจากการสร้าง Component ที่จำเป็นและวาง Route ของแต่ละหน้า จากนั้นจึง Implement แต่ละหน้าตาม User Flow
3. Test ใช้ Acceptance Test ในการตรวจสอบการทำงานของ Website ว่าตรงกับ Business Logic ของโปรเจคหรือไม่
4. Deploy โดยใช้ Docker ในการ Deploy

### Backend
<p align="center">
<img width="600" src="https://user-images.githubusercontent.com/56312673/167609610-160a4ddf-5e44-466d-b719-dd2d48241333.PNG">
</p>

1. Design API ออกแบบ API ในการจัดการข้อมูลของ รายรับ-รายจ่าย ตามหลัก CRUD คือ Create, Read, Update, Delete และ มีการกำหนด Endpoint, รูปแบบการ Request โดยกำหนด API Method GET, POST, PUT, DELETE และรูปแบบการ Response ในรูปแบบของ JSON ของ API ในการทำ Request
2. Develop จะใช้ NodeJS ในการสร้างและการทำงานของ API
3. Test API ด้วย Postman
4. Deploy โดยใช้ Docker จะใช้ Docker

### Database

<p align="center">

<img width="750" src="https://user-images.githubusercontent.com/56312673/167591031-e9213b14-3b3a-454d-a4ee-fc915d5e59e4.PNG" >

</p>


***


<a href="#top">Back to top</a>