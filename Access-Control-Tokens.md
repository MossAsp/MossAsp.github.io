---
---
 
# Apimongkol Cheanpracha
 
## Access Control Tokens
 
## คำนิยามจาก CISSP
 
*The system grants or denies access based on whether the token is valid at the point where it is read, taking into account conditions such as time, date, day of the week, or holidays.*
 
(สรุปความจาก [CISSP Glossary](https://www.isc2.org/certifications/cissp/cissp-student-glossary))
 
## คำนิยามจาก IETF
 
*An access token is a credential issued to a client that represents an authorization to access protected resources, with a specific scope and lifetime, so the client can use it instead of the resource owner's password.*
 
(สรุปความจาก [RFC 6749](https://www.rfc-editor.org/rfc/rfc6749))
 
## คำแปลจาก AI
 
### Claude
 
*Access Control Tokens (โทเคนควบคุมการเข้าถึง) คือสิ่งที่ใช้แทนสิทธิ์ของผู้ใช้หรือแอปพลิเคชันในการเข้าถึงระบบหรือทรัพยากร อาจเป็นอุปกรณ์จริง เช่น คีย์ฟอบสร้างรหัสครั้งเดียว หรือข้อมูลดิจิทัล เช่น access token ระบบจะตรวจโทเคนก่อนอนุญาต โดยโทเคนมักจำกัดขอบเขตและมีอายุการใช้งาน จึงไม่ต้องเปิดเผยรหัสผ่านจริง*
 
### ChatGPT
 
*Access-Control-Tokens แปลว่า โทเค็นควบคุมการเข้าถึง หมายถึง รหัสหรือข้อมูลที่ใช้กำหนดและตรวจสอบสิทธิ์ในการเข้าถึงระบบ ข้อมูล หรือทรัพยากรต่าง ๆ ว่าผู้ใช้สามารถเข้าถึงส่วนใดได้บ้าง*
 
## ตัวอย่างในโลกความเป็นจริง
 
1. **แอปธนาคารและคีย์ฟอบ OTP** เวลาโอนเงินจำนวนมาก ธนาคารให้กรอกรหัสที่เปลี่ยนทุก 30-60 วินาทีจากโทเคนในแอปหรืออุปกรณ์ แม้คนอื่นรู้รหัสผ่านของเรา ก็ยังเข้าถึงบัญชีไม่ได้ถ้าไม่มีโทเคน
2. **Login with Google / GitHub** เมื่อเราอนุญาตให้แอปหนึ่งเข้าถึงข้อมูลของเรา ระบบจะออก access token ที่จำกัดสิทธิ์และมีวันหมดอายุให้แอปนั้น โดยแอปไม่ได้รู้รหัสผ่านของเราเลย
3. **บัตรพนักงานเข้าออกอาคาร** บัตรใช้ผ่านประตูได้เฉพาะวันและเวลาทำงาน เมื่อสแกนในวันหยุดหรือนอกเวลา ระบบจะปฏิเสธแม้บัตรจะเป็นของจริง เพราะระบบตรวจเงื่อนไขเวลาและวันที่ ณ จุดที่อ่านบัตรด้วย
4. **ความเสี่ยง: โทเคนถูกขโมย** ถ้าโทเคนรั่วไหล (เช่น ถูกเผลอ commit ขึ้น GitHub สาธารณะ) ผู้โจมตีสามารถใช้โทเคนนั้นเข้าระบบได้ทันทีโดยไม่ต้องใช้รหัสผ่าน แนวทางป้องกันคือกำหนดอายุสั้น จำกัดสิทธิ์ให้น้อยที่สุด ใช้ HTTPS เก็บโทเคนอย่างปลอดภัย และเพิกถอนทันทีเมื่อสงสัยว่ารั่ว
## แหล่งข้อมูลอ้างอิง
 
- [CISSP Glossary](https://www.isc2.org/certifications/cissp/cissp-student-glossary)
- [Internet Engineering Task Force (IETF), RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749)
 
