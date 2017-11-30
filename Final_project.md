### Pocket Schedule
***
Pocket Schedule เป็นAndroid Application ที่ทำขึ้นมาเพื่อจัดเก็บตารางสอนต่างๆ โดยใช้Facebook API และ Firebase APIเพื่อจัดเก็บและย้ายข้อมูลกรณีที่ต้องการจะย้ายเครื่อง

### Feature
***
* Login facebook เพื่อจัดเก็บข้อมูลตารางสอน
* ใส่ข้อมูลต่างๆ เพื่อสร้างตารางสอน แล้วนำมาจัดแสดงตามวัน
* แชร์ภาพตารางสอนลง Facebook

### User Interface
***

### APIs
***
* Facebook Login API
  * https://developers.facebook.com/docs/facebook-login/android
  * ตัวอย่าง response ของAPI
    * ได้ Access Token สำรหับ Authentication

* Firebase API
  * https://firebase.google.com/docs/database/android/start/
  * ตัวอย่างของ parameter ที่ส่งไปยัง API
    * ส่ง Access Token และชื่อตารางไปเพื่อ Query ข้อมูลออกมา
  * ตัวอย่าง response ของAPI
    * ได้ข้อมูลที่ Query ออกมา เป็นObject