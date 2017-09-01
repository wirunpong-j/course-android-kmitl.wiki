# MVC (Model View Controller)
คือ การกำหนดมาตรฐานในการแยกแต่ละส่วนการทำงานของโปรแกรมออกมาเป็น Object โดยจะแบ่งเป็น 3 ส่วน ได้แก่

**Model** : ส่วนที่เอาไว้ใช้งานกับข้อมูลดิบ ซึ่งจะทำงานก็ต่อเมื่อ Controller เรียกใช้หรือต้องการข้อมูล โดย Model นั้นจะทำการส่งข้อมูลไปให้ Controller จัดการ <br>
**View** : การแสดงผลทางหน้าจอทุกอย่าง หรือที่เรียกว่า User Interface นั้นเอง <br>
**Controller** : ส่วนที่ประมวลผล รับคำสั่ง เก็บ Event เก็บ Logic ต่างๆ ของโปรแกรม เพื่อติดต่อระหว่าง Model กับ View

**`TIP 1:`** วิธีการดูรายละเอียด View Layout ต่าง ๆ ของ Mobile App โดยใช้เครื่องมือ UIAutomator Viewer <br>
โดยสามารถ Run ใน Terminal หรือ cmd โดยใส่คำสั่งนี้ <br> >>>`$ANDROID_HOME/tools/bin/uiautomatorviewer` <<<

# Workshop

**MainActivity.java** : ทำหน้าที่เป็น Controller <br>
**DotView.java** : ทำหน้าที่เป็น View <br>
**Dot.java** : ทำหน้าที่เป็น Model

ทำ App สร้างจุดวงกลมบนจอ โดยให้ ถ้าคลิกปุ่ม Random Dot จะมีจดวงกลมขึ้นบนหน้าจอบนตำแหน่งสุ่ม

![](https://github.com/wirunpong-j/course-android-kmitl/blob/master/lab/lab03/Wiki/Dot-01.gif)

### สิ่งที่ทำเพิ่ม (Extra)

**1. มีปุ่ม Clear Dot เมื่อคลิก จะทำการล้างจุดบนหน้าจอทั้งหมด** : ซึ่งวิธีที่ใช้คือ เมื่อทำการสร้าง Object Dot ใหม่ทุกครั้ง ให้ทำการ Add Object ลงไปใน `ArrayList<Dot>` แล้วค่อยแสดงผลที่ View (DotView) ซึ่งเมื่อเรากดปุ่ม Clear Dot แล้ว Controller จะทำการเช็คและเข้า Method เพื่อ Clear ข้อมูลใน `ArrayList<Dot>` ทั้งหมด และแสดงผลทางหน้าจออีกครั้ง

![](https://github.com/wirunpong-j/course-android-kmitl/blob/master/lab/lab03/Wiki/Dot-02.gif)

**2. เมื่อมีการสร้างจุด ให้สุ่มสีด้วย** : วิธีที่ใช้คือ **Class Paint** นั้นจะมี **Method** ที่ชื่อว่า<br> `.setARGB(int a, int r, int g, int b)` <br>
โดยจะต้องใส่ค่า
- Alpha (a) : ค่าความโปร่งแสงตั้งแต่ 0-255 ถ้าใส่ 0 จะโปร่งแสงหรือล่องหนนั้นเอง <br>
- R : ค่าสีแดง ตั้งแต่ 0-255 <br>
- G : ค่าสีเขียว ตั้งแต่ 0-255 <br>
- B : ค่าสีน้ำเงิน ตั้งแต่ 0-255

โดยแต่ละค่านั้น เราจะใช้ **Class Random** ในการสุ่มเลข Integer ตั้งแต่ 0-255 เมื่อได้ค่ามาจะเก็บไว้ใน Object ของแต่ละจุดซึ่ง **Model (Dot)** นั้นจะสามารถเก็บค่าสีทั้ง RGB ได้ และเมื่อจะทำการแสดงบนหน้าจอก็จะทำการเรียกข้อมูลใช้สีของ Object แต่ละตัว โดยเซตในช่อง R G และ B ส่วน A นั้นเราจะ Fix ให้เป็น 255 เพื่อไม่ให้มันจางหายไป ตาม code ด้านล่าง <br>
`paint.setARGB(255, dot.getColor_r(), dot.getColor_g(), dot.getColor_b());` <br>
`canvas.drawCircle(dot.getCenterX(), dot.getCenterY(), dot.getRadius(), paint);`

**3. สามารถสร้างจุดได้โดย แตะบนหน้าจอตรงไหนสร้างจุดตรงนั้น** : ในส่วนของ **View (DotView)** นั้นจะมี **Listener** สำหรับการสัมผัสที่หน้าจอ ซึ่งก็คือ **Method** `onTouch(View view, MotionEvent motionEvent) `โดยต้อง **Override Method** มาใช้ ซึ่งเมื่อเราสัมผัสที่จอ `motionEvent` จะทำการเก็บค่าที่เกี่ยวกับการสัมผัสทุกอย่าง เช่น ตำแหน่ง X,Y ที่แตะ หรือจะเป็น แตะค้าง, แตะแล้วปล่อย เป็นต้น ซึ่งในกรณีนี้ จะใช้ Event เมื่อแตะแล้วปล่อยแล้วค่อยสร้างจุด จากนั้นเอา Method ที่ใช้สำหรับการสร้างจุดที่มีอยู่แล้ว มาใช้ใน **Method** `onTouch` ให้มันสร้างจุดบนหน้าจอ เสร็จสิ้น

![](https://github.com/wirunpong-j/course-android-kmitl/blob/master/lab/lab03/Wiki/Dot-03.gif)

**4. สามารถลบจุด เมื่อสัมผัสที่หน้าจอตำแหน่งเดิมที่มีจุดอยู่แล้ว** : วิธีทำคือ เนื่องจากเราเก็บ Object **Model (Dot)** ทั้งหมดไว้ใน `ArrayList<Dot>` แล้วค่อยไปแสดงผลเรียบร้อยแล้ว ใน **Model (Dot)** นั้นเราได้ทำการเก็บตำแหน่ง **X,Y** และ **Radius** ไว้เรียบร้อยแล้ว ซึ่งวิธีเช็คว่า จุดนั้นอยู่บนหน้าจอหรือไม่นั้น เราจะทำการวนลูปใน `ArrayList<Dot>` เรียก **Dot** มาทีละตัวและเช็คว่า ระยะทางระหว่างจุดสองนั้นมีค่าน้อยกว่าหรือเท่ากับรัศมีของจุดหรือไม่<br>
**โดยจะใช้สูตรระยะห่างระหว่างจุดในการคำนวน<br>**
`double distance = Math.pow(Math.pow(x1 - x2, 2) + Math.pow(y1 - y2, 2), 0.5);`

**ตัวอย่างเช่น** **จุดที่มีอยู่แล้วในหน้าจออยู่ในตำแหน่ง** `X1 = 100, Y1 = 100, Radius = 10` และ**ตำแหน่งที่สัมผัสหน้าจอ**มี `X2 = 102, Y2 = 102`

เมื่อเข้าสูตรจะได้ **distance = 2.82843...** ซึ่ง `distance <= radius ( 2.82 <= 10)` ซึ่งพิสูจน์ได้ว่า จุดที่สัมผัสลงไปนั้นอยู่ในวงกลม

เมื่อเช็คเสร็จแล้ว จะทำการลบ Object นั้นที่อยู่ใน ArrayList<Dot> ทันที โดยใช้ Method .remove(Dot) และส่ง ArrayList<Dot> แสดงผลที่หน้าจออีกครั้งนึง

![](https://github.com/wirunpong-j/course-android-kmitl/blob/master/lab/lab03/Wiki/Dot-04.gif)

**`TIP 2:`** ไม่ควร **Hard Code** เขียน **String** ลงในไฟล์สคริป `.xml` ของ **Layout**  เพราะว่าบางทีมันจะมองเป็น **Multi Language** โดยวิธีแก้เราต้องไปเซตค่า **String** ที่ไฟล์ `String.xml` แทน แล้วอ้างอิงโดยใช้ตัวแปรที่สร้างใน `String.xml` แทน เช่น

ในไฟล์ `String.xml` มี `<string name="random_dot_button">Random Dot</string>`<br>
เวลาเรียกใช้ให้เรียก `@string/random_dot_button` แทน