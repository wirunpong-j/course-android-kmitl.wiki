# Lab04 : Intent And Filter
**Intent** คือ การย้ายจาก Activity หนึ่งไปยังอีก Activity หนึ่ง แบ่ง Intent ได้ 2 ประเภท คือ <br>
- **Explicit Intent** คือ การย้ายหน้าโดยระบุชื่อ Component ของเป้าหมาย ภายใน Application เดียวกันเท่านั้น

> Ex. Code การย้ายหน้าจาก FirstActivity ไปยัง SecondActivity <br>
`````Intent intent = new Intent(FirstActivity.this, SecondActivity.class);`````<br>
`````startActivity(intent);`````

- **Implicit Intent** คือ การย้ายหน้า โดยการไม่ระบุชื่อ Component ของเป้าหมาย แต่จะไปยัง Application อื่น ๆ เช่น แชร์รูปภาพในเครื่องไปยัง Facebook

> Ex. Code การส่งข้อมูลหรือย้ายหน้าไปยัง Application อื่น ๆ <br>
```````````Intent intent = new Intent(Intent.ACITON_SEND);``````````` <br>
```````````intent.setType("text/plain");``````````` <br>
```````````startActivity(intent);```````````

**Intent And Extra** คือ การส่งข้อมูล (Data) ไปกับ Intent
> Ex. Code เมื่อเราต้องการส่งค่า x จากหน้า FirstActivity ไปยังหน้า SecondActivity <br><br>
**หน้า FirstActivity** <br>
```````````int x = 100;```````````<br>
```````````Intent intent = new Intent(FirstActivity.this, SecondActivity.class);```````````<br>
```````````intent.putExtra("xValue", x)``````````` <<< โดยจะหมายถึงส่งค่า X ไปในชื่อตัวแปรที่ชื่อว่า xValue <br>
```````````startActivity(intent);```````````<br><br>
**หน้า SecondActivity** <br>
```````````int x = getIntent().getIntExtra("xValue", 0);``````````` <<< โดยจะหมายความว่ารับค่าจากตัวแปรที่ชื่อว่า xValue ที่เราตั้งไว้หน้า FirstActivity แต่ถ้าไม่มีตัวแปรนี้อยู่ให้ Set ค่าเป็น Default คือ 0
