ชื่อ นายวสิษฐ์พล นาสกุล ชวลิต
รหัสนักศึกษา 6714951009

Multithreading & Docker Lab
โครงสร้าง repo

```
Multithreading/
├── images/
├── Multithreading.py      # แบบฝึกหัดที่ 1
├── Asynchronous.py
├── Project/               # Button Click Logger (Flask + Docker)
│   ├── app/
│   │   ├── templates/index.html
│   │   ├── app.py
│   │   └── log.txt
│   ├── Dockerfile
│   ├── requirements.txt
│   └── users.py
└── README.md
```


แบบฝึกหัดที่ 1: Multithreading

ใช้ threading ดาวน์โหลดหลาย URL พร้อมกันด้วยไลบรารี requests แต่ละ thread จะพิมพ์ข้อความตอนเริ่มและตอนดาวน์โหลดเสร็จ พร้อม HTTP Status Code

วิธีรัน
powershell
py -m pip install requests
py Multithreading.py
ผลการทำงาน

ผลการรัน Multithreading.py
ทั้ง 3 URL เริ่มดาวน์โหลดพร้อมกัน และเสร็จไม่ตรงตามลำดับที่เริ่ม ซึ่งแสดงว่าแต่ละ thread ทำงานขนานกันจริง
URL	Status Code	ความหมาย
rbru.ac.th	200	สำเร็จ
upload.wikimedia.org	429	Too Many Requests (เซิร์ฟเวอร์จำกัดจำนวนคำขอ)
ox.ac.uk	403	Forbidden (เซิร์ฟเวอร์ปฏิเสธคำขอจากสคริปต์)
<img width="1109" height="622" alt="Screenshot 2026-12-11 124739" src="https://github.com/user-attachments/assets/786b52e1-e867-499b-bb59-15b7bd573653" />
# Button Click Logger (Flask + Docker)

เว็บแอป Flask ที่มีปุ่ม 5 ปุ่ม เมื่อกดปุ่มจะบันทึกข้อความลงไฟล์ `log.txt`
โดยรันอยู่ใน Docker container และ mount `log.txt` ออกมาที่เครื่อง host

## โครงสร้างโปรเจกต์

```
Project/
├── app/
│   ├── templates/
│   │   └── index.html
│   ├── app.py
│   └── log.txt
├── Dockerfile
├── requirements.txt
└── users.py
```

## วิธีรัน

```powershell
cd Project
docker build -t button-click-logger .
docker run -p 5000:5000 -v "${PWD}\app\log.txt:/app/log.txt" button-click-logger
```

จากนั้นเปิด http://localhost:5000

## ผลการทำงาน

### หน้าเว็บและการรัน container

![หน้าเว็บ Click a Button และ docker run]
<img width="1920" height="1080" alt="Screenshot 2026-12-11 130754" src="https://github.com/user-attachments/assets/b71da89e-338c-484a-b2ec-d3a528c35fe9" />

### กดปุ่มแล้วบันทึกลง log.txt

![ผลลัพธ์ Logged และไฟล์ log.txt]
<img width="1920" height="1080" alt="Screenshot 2026-12-11 131613" src="https://github.com/user-attachments/assets/786e6292-4696-4e00-ab9c-45c83d9013bb" />
