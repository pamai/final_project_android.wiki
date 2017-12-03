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
หน้า Login
![](https://github.com/pamai/final_project_android/blob/master/Screenshot/Screenshot_1512045716.png)

หน้าแสดงตารางสอนเมื่อไม่มีวิชาเรียนในวันนั้น
![](https://github.com/pamai/final_project_android/blob/master/Screenshot/Screenshot_1512045765.png)

หน้าเพิ่มวิชาเรียน
![](https://github.com/pamai/final_project_android/blob/master/Screenshot/Screenshot_1512045831.png)
![](https://github.com/pamai/final_project_android/blob/master/Screenshot/Screenshot_1512045834.png)

หน้าแสดงตารางสอนเมื่อมีวิชาเรียน
![](https://github.com/pamai/final_project_android/blob/master/Screenshot/Screenshot_1512045842.png)

หน้าMenu แชร์และLogout
![](https://github.com/pamai/final_project_android/blob/master/Screenshot/Screenshot_1512045846.png)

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

### Video
***
https://youtu.be/IRVIU1u0sCo

### APK
***
https://drive.google.com/file/d/1HGkAPS9YU2O8_rK029FW9BpjBGKO0wuE/view?usp=sharing