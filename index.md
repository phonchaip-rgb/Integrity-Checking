---
title: Integrity Checking in Linux
---

# Integrity Checking in Linux

> ผู้จัดทำ: Phonchai Phutthakoed  
> Student ID: 6730200626

## ภาพการทดลอง

![ผลการทดลอง Integrity Checking บน CentOS 7](./integrity-checking.png)

## สรุปผลการทดลอง

เมื่อแก้ไขเนื้อหาของไฟล์จาก `KUSRC` เป็น `Phonchai1234` ค่า SHA-256 ของไฟล์เปลี่ยนไป ดังนั้นการเปรียบเทียบค่า Hash ก่อนและหลังจึงสามารถตรวจสอบได้ว่าเนื้อหาของไฟล์มีการเปลี่ยนแปลงหรือไม่ โดยไม่จำเป็นต้องเปรียบเทียบเนื้อหาทีละตัวอักษร
