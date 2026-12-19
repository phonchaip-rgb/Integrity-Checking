---
title: Integrity Checking in Linux
---

# Integrity Checking in Linux

> ผู้จัดทำ: Phonchai Phutthakoed  
> Student ID: 6730200626

## ขั้นตอนการทดลอง

### 1. สร้างไฟล์

ใช้คำสั่ง `echo` สร้างไฟล์ชื่อ `phonchai.txt` และกำหนดเนื้อหาเริ่มต้นเป็น `KUSRC`

```bash
echo KUSRC > phonchai.txt
```

### 2. แสดงเนื้อหาของไฟล์

```bash
cat phonchai.txt
```

ผลลัพธ์

```text
KUSRC
```

### 3. ตรวจสอบค่า Hash ก่อนแก้ไข

```bash
sha256sum phonchai.txt
```

ผลลัพธ์

```text
1596dc5fabfc20ecf1aefcddb99ba09ce73e44564eeba36ee725c49b59aa4511  phonchai.txt
```

### 4. แก้ไขไฟล์

ใช้คำสั่ง `echo` พร้อมเครื่องหมาย `>` เพื่อเขียนทับเนื้อหาของไฟล์เดิม

```bash
echo Phonchai1234 > phonchai.txt
```

### 5. แสดงเนื้อหาหลังแก้ไข

```bash
cat phonchai.txt
```

ผลลัพธ์

```text
Phonchai1234
```

### 6. ตรวจสอบค่า Hash หลังแก้ไข

```bash
sha256sum phonchai.txt
```

ผลลัพธ์

```text
45bca36403fb74355d404185ff05a672326d37af03c418d06dbb1d10f7e2705f  phonchai.txt
```

## ภาพการทดลอง

![ผลการทดลอง Integrity Checking บน CentOS 7](./integrity-checking.png)

## สรุปผลการทดลอง

เมื่อแก้ไขเนื้อหาของไฟล์จาก `KUSRC` เป็น `Phonchai1234` ค่า SHA-256 ของไฟล์เปลี่ยนไป ดังนั้นการเปรียบเทียบค่า Hash ก่อนและหลังจึงสามารถตรวจสอบได้ว่าเนื้อหาของไฟล์มีการเปลี่ยนแปลงหรือไม่ โดยไม่จำเป็นต้องเปรียบเทียบเนื้อหาทีละตัวอักษร
