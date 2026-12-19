# MR16 RTA Analyzer

แอปวิเคราะห์ RTA 31-Band + ตัวจับไมค์หอน + SPL Meter + แนวทางตั้ง EQ/Delay สำหรับ Midas MR16 (ออฟไลน์ 100%)

## สร้างไฟล์ APK ผ่าน GitHub
1. สร้าง Repository ใหม่บน GitHub (เช่น `mr16-rta-analyzer`)
2. อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ **รวมโฟลเดอร์ `.github`** (ถ้าอัปผ่านเว็บ ให้ลากโฟลเดอร์ทั้งชุดลงไป)
3. เปิดแท็บ **Actions** รอ workflow "Build MR16 RTA Android APK" ขึ้นเครื่องหมายถูกสีเขียว (ประมาณ 3-6 นาที)
   - ถ้าไม่เริ่มเอง กด **Run workflow**
4. เข้าไปที่ run นั้น ส่วน **Artifacts** ดาวน์โหลด `MR16-RTA-Analyzer-APK` แล้วแตก ZIP จะได้ `app-debug.apk`
5. ติดตั้งบนมือถือ Android (เปิดอนุญาตติดตั้งจากแหล่งที่ไม่รู้จัก) แล้วอนุญาตสิทธิ์ไมค์ตอนเปิดแอปครั้งแรก

## ใช้งานบน Chrome โดยไม่ต้องทำ APK
เปิด `www/index.html` ได้เลย ถ้าจะใช้ไมค์ให้เปิดผ่าน https หรือ `http://localhost`
(เช่น รัน `python3 -m http.server` ในโฟลเดอร์ `www`)
