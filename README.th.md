# SAPI Manager

ตั้งค่าเสียงพูด SAPI 5 ของ Windows จากหน้าต่างเล็กๆ หน้าเดียว: เลือกเสียงพูดเริ่มต้น ความเร็ว และลำโพงที่ใช้พูด ฟังตัวอย่างก่อนได้ ซ่อนเสียงที่ไม่ได้ใช้จากทุกโปรแกรม และเอาเสียง OneCore ของ Windows เช่น Microsoft Pattara ภาษาไทย มาใช้เป็นเสียง SAPI 5 ได้

ใช้แทนหน้าตั้งค่าเสียงพูดใน `sapi.cpl` ที่ Windows 11 ไม่ให้เปิดตรงๆ แล้ว SAPI Manager เป็นไฟล์ `.exe` ไฟล์เดียว ไม่ต้องติดตั้ง หน้าต่างใช้ปุ่มมาตรฐานของ Windows ใช้ปุ่ม Tab กับโปรแกรมอ่านหน้าจออย่าง NVDA ได้ หน้าโปรแกรมเป็นภาษาอังกฤษ

English manual: [README.md](README.md)

## ดาวน์โหลด

โหลดตัวล่าสุด: [SapiManager.zip](https://github.com/oabi-siriwat/SapiManager/releases/latest/download/SapiManager.zip)

ลิงก์นี้ได้ตัวใหม่ล่าสุดเสมอ แตกไฟล์ zip แล้วจะได้โฟลเดอร์ SapiManager มี `SapiManager.exe` กับคู่มือภาษาไทยและอังกฤษ เปิด `SapiManager.exe` จากโฟลเดอร์นั้น อย่าเปิดจากในไฟล์ zip หน้า [release ล่าสุด](https://github.com/oabi-siriwat/SapiManager/releases/latest) มีไฟล์ checksum ด้วย

ไฟล์นี้ไม่ได้เซ็นชื่อ Windows SmartScreen อาจเตือนว่าไม่รู้จักผู้ทำ ให้เลือก More info แล้วเลือก Run anyway

## สิ่งที่ต้องมี

- Windows 10 หรือ Windows 11
- .NET Framework 4 ซึ่งมากับ Windows อยู่แล้ว
- การซ่อนเสียงและการเพิ่มเสียง OneCore เปลี่ยนเสียงของทั้งเครื่อง ถ้า Windows ถามยืนยัน (UAC) ให้เลือก Yes ถ้าตั้ง UAC ไว้ไม่ให้ถาม และใช้บัญชีผู้ดูแลระบบอยู่ ก็จะไม่ถามอะไร

## วิธีใช้

1. เปิด `SapiManager.exe`
2. เลือกเสียงที่ Voice selection กด Preview Voice (Alt+P) เพื่อฟังตัวอย่าง กดปุ่มเดิมอีกครั้งเพื่อหยุด
3. ปรับ Voice speed (Alt+D) ด้วยลูกศร ตั้งแต่ -10 ถึง 10 ข้อความข้างๆ บอกว่า Normal (ปกติ), Faster (เร็วขึ้น) หรือ Slower (ช้าลง)
4. เลือกลำโพงที่ Audio output (Alt+U) หรือปล่อยไว้ที่ Default audio device (อุปกรณ์เสียงหลักของ Windows)
5. กด OK เพื่อบันทึกและปิด หรือ Apply (Alt+A) เพื่อบันทึกแล้วอยู่ต่อ

จากนั้นโปรแกรมที่ใช้เสียงเริ่มต้นของ SAPI 5 จะพูดด้วยเสียงนี้ ทั้งโปรแกรม 32 บิตและ 64 บิต เสียงที่มีคำว่า "(64-bit only)" หรือ "(32-bit only)" ต่อท้าย จะใช้ได้เฉพาะโปรแกรมแบบนั้น

## SAPI 5 voices (Alt+5)

รายการเสียง SAPI 5 ในเครื่องแบบติ๊กได้ เสียงที่ติ๊กไว้ทุกโปรแกรมใช้ได้ และอยู่ในรายการ Voice selection เอาติ๊กออกแล้วกด OK เสียงนั้นจะถูกซ่อนจากทุกโปรแกรม รวมทั้ง NVDA เสียงที่ซ่อนไม่ได้ถูกลบ ติ๊กกลับเมื่อไหร่ก็กลับมาเหมือนเดิม

Microsoft David Desktop กับ Microsoft Zira Desktop ไม่อยู่ในรายการนี้ เพราะ Windows ล็อกไว้ ซ่อนไม่ได้ แต่ยังเลือกที่ Voice selection ได้ตามปกติ

## OneCore voices (Alt+O)

รายการเสียง OneCore ของ Windows เช่น Microsoft Pattara (ภาษาไทย), Mark, David และ Zira ปกติโปรแกรม SAPI 5 มองไม่เห็นเสียงพวกนี้ ติ๊กเสียงที่ต้องการแล้วกด OK เสียงนั้นจะกลายเป็นเสียง SAPI 5 และอยู่ในรายการ Voice selection เอาติ๊กออกเพื่อเอาออกได้ เสียง OneCore ที่โปรแกรมอื่นเพิ่มไว้ จะมีคำว่า "added by another program" ต่อท้าย และเอาติ๊กออกจากที่นี่ไม่ได้

## ปุ่มลัด

- Alt+V: Voice selection
- Alt+T: ข้อความสำหรับฟังตัวอย่าง
- Alt+P: Preview Voice / Stop
- Alt+D: Voice speed
- Alt+U: Audio output
- Alt+5: SAPI 5 voices
- Alt+O: OneCore voices
- Alt+A: Apply
- Enter: OK, Escape: Cancel

## สัญญาอนุญาต

SAPI Manager ใช้ฟรี และแบ่งให้คนอื่นได้ถ้าไม่แก้ไฟล์ ดูที่ [LICENSE](LICENSE)
