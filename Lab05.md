# Lab05 : Fragment
## What is Fragment ?
**Fragment** คือ Component ที่หยิบความสามารถของ Activity มาใช้ โดยจะช่วยแยกการทำงานออกเป็นส่วนๆ โดยที่ไม่ให้ Activity ทำงานจนมากเกินไป ซึ่งจุดเด่นของ **Fragment** ก็คือสามารถนำไปใช้งานซ้ำได้ **(Reusable)** โดยแต่ละ Activity สามารถมี **Fragment** ได้หลายตัวก็ได้ แต่ **Fragment** แต่ละตัวนั้นก็จะเหมือนกันหรือไม่เหมือนกันก็ได้ จึงทำให้มียืดหยุ่นในการนำไปใช้งานค่อนข้างสูงมาก

## Create Fragment
1. ทำการเพิ่ม Tag < fragment > ลงไปใน Activity <br>
>  Ex. Fragment Code in Activity

```
<fragment
        android:id="@+id/fragment"
        android:name="kmitl.lab03.wirunpong58070126.ContainerFragment"
        android:layout_width="0dp"
        android:layout_height="530dp"
        android:layout_marginLeft="8dp"
        android:layout_marginRight="8dp"
        android:layout_marginTop="6dp"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintRight_toRightOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        tools:layout="@layout/fragment_container"
        app:layout_constraintHorizontal_bias="0.0" />
```

