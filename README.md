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

![หน้าเว็บ Click a Button และ docker run](images/app-home.png)

### กดปุ่มแล้วบันทึกลง log.txt

![ผลลัพธ์ Logged และไฟล์ log.txt](images/log-result.png)
