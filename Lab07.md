# Retrofit + OKHttp
Android Network Library : HttpsURLConnection, Volley, **Retrofit + OKHttp**, Fast Android Networking

การแลกเปลี่ยนข้อมูลกับ Server เราจะได้ข้อมูลมาในรูปของไฟล์ json หรือ xml โดยส่วนมากจะใช้ json เพราะว่า เก็บข้อมูลเป็น key-value ทำให้อ่านง่าย อีกทั้งยังประหยัด bandwidth และมีตัวช่วยในการ parse ข้อมูล

> ex. json file <br>

```json
{
  "name": "Bell",
  "age": 21,
  "car": [{
      "model": "Ford"
    },
    {
      "model": "BMW"
    }] 
}
```



# Lab

**method ในการรับ-ส่งข้อมูล ผ่าน api จะใช้ GET กับ POST**

### การเชื่อมต่อ api ด้วย retrofit

1. เพิ่ม permission เชื่อมต่อ Internet ลงใน Manifest File

    `<uses-permission android:name="android.permission.INTERNET"/>`

2. Add Retrofit Library  ลงใน build.gradle

   ```
   compile 'com.squareup.retrofit2:retrofit:2.3.0'
   compile 'com.google.code.gson:gson:2.8.1'
   compile 'com.squareup.retrofit2:converter-scalars:2.3.0'
   compile 'com.squareup.retrofit2:converter-gson:2.3.0' 
   ```

3. สร้าง Interface API
  ```java
  public interface Api {
  	String BASE = "https://us-central1-retrofit-course.cloudfunctions.net";
  	@GET("/getProfile")
  	Call<UserProfile> getProfile(@Query("user") String user);
  } 
  ```

4. สร้าง Method สำหรับดึงข้อมูลจาก API (GET)
```java
private void getUserProfile(String name) {
 	OkHttpClient client = new OkHttpClient.Builder().build();
 	Retrofit retrofit = new Retrofit.Builder()
 				.baseUrl(Api.BASE)
 				.client(client)
 				.addConverterFactory(GsonConverterFactory.create())
                .build();
 	Api api = retrofit.create(Api.class);
 	api.getProfile(name).enqueue(new retrofit2.Callback<UserProfile>() {
 		@Override
 		public void onResponse(retrofit2.Call<UserProfile> call, 
 						retrofit2.Response<UserProfile> response) 
 		{
 			Log.d(TAG, "onResponse: " + response.body());
 		}
    	@Override
 		public void onFailure(retrofit2.Call<UserProfile> call, 
 								Throwable t) 
        {
 			Log.d(TAG, "onFailure");
 		}
    });
	}
```

