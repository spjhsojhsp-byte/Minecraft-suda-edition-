# Minecraft Suda Edition (เซิร์ฟเวอร์ Bedrock)

ชุดตั้งค่าเซิร์ฟเวอร์ Minecraft Bedrock แบบ Docker สำหรับเล่นกับเพื่อน ดัดแปลงจาก
[LomotHo/minecraft-bedrock](https://github.com/LomotHo/minecraft-bedrock) (Apache License 2.0)

> โปรเจกต์นี้ไม่เกี่ยวข้องกับ Mojang หรือ Microsoft ตัวเซิร์ฟเวอร์ดาวน์โหลดจากเว็บทางการของ Mojang ตอนสร้างอิมเมจ
> ผู้เล่นแต่ละคนยังต้องมี Minecraft Bedrock ของแท้เพื่อเข้าเล่น

## ช่วยโทรศัพท์แรงน้อยได้แค่ไหน

- โลกเก็บบนเครื่องเซิร์ฟเวอร์ ไม่กินพื้นที่โทรศัพท์
- ฝั่งเซิร์ฟเวอร์ลดภาระได้ด้วย `server.properties.suda`
- **ขนาดตัวเกมบนโทรศัพท์ไม่ลด** ต้องลงเกมเต็มตามปกติ

## วิธีรัน (เครื่องที่ลง Docker แล้ว)

```bash
git clone https://github.com/spjhsojhsp-byte/Minecraft-suda-edition-.git
cd Minecraft-suda-edition-
docker compose up -d --build
```

ครั้งแรกจะสร้างโฟลเดอร์ `data/` อัตโนมัติ (โลก, `server.properties`, `allowlist.json`)

## ตั้งค่าให้เบาลง

เปิดไฟล์ `data/server.properties` แล้วแก้ตามตัวอย่างใน `server.properties.suda` จากนั้นรีสตาร์ท

```bash
docker restart suda-mcpe
```

## เข้าเล่นจากโทรศัพท์

เพิ่มเซิร์ฟเวอร์ใน Minecraft: Play > Servers > Add Server ใส่ IP ของเครื่องเซิร์ฟเวอร์ พอร์ต `19132`
ถ้าอยู่คนละเครือข่าย ต้องเปิดพอร์ต UDP 19132 ที่เราเตอร์

## จัดการเซิร์ฟเวอร์

```bash
docker attach suda-mcpe        # เข้าคอนโซลเกม (ออกด้วย ctrl+p แล้ว ctrl+q)
docker compose down            # หยุดเซิร์ฟเวอร์
cp -r data data.bak            # สำรองข้อมูลก่อนอัปเกรด
```

## เครดิต

- LomotHo (ต้นฉบับ), Mojang (Bedrock Dedicated Server)
