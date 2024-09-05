## Retrofit
- 서버와 클라이언트 간 http 통신을 위한 라이브러리로, OkHttp 라이브러리를 기반
- 기존에 사용했던 AsyncTask로 서버와의 통신을 구현하는 것은 어렵고 시간이 많이 소요되는 반면, retrofit은 가독성이 좋으며 간편하게 사용할 수 있다는 것이 장점
<br/>
<br/>


## Retrofit 객체 생성
- 서버 호출이 필요할 때마다 객체를 생성하는 것은 비효율적이기 때문에 Object로 생성
```

object RetrofitInstance{

        private const val BASE_URL = "http://10.0.2.2:3000/"

        var builder = OkHttpClient().newBuilder()
        var okHttpClient = builder
                .connectTimeout(1000, TimeUnit.SECONDS)   //소켓타임아웃방지
                .readTimeout(1000,TimeUnit.SECONDS)
                .writeTimeout(1000, TimeUnit.SECONDS)
                .followRedirects(false)
                .build()
        
        var gson=GsonBuilder().setLenient().create()
        
        val client = Retrofit
            .Builder()
            .baseUrl(BASE_URL)
            .addConverterFactory(GsonConverterFactory.create(gson))  //gson객체추가
            .addCallAdapterFactory(CoroutineCallAdapterFactory())
            .client(okHttpClient)
            .build()

        fun getInstance() : Retrofit {
            return client
        }
}
```


## HTTP 요청과 응답
- 코루틴 suspend사용 : 비동기처리. 네트워크 요청을 코루틴 내에서 실행하면, 요청이 진행되는 동안 UI는 정상적으로 작동하며, 요청이 완료되면 결과를 처리할 수 있음
```
interface MyApi {

    //최신글게시판-전체데이터가져오기
    @GET("home2")
   suspend fun gethome2():ArrayList<rvhome2>  

    //카테고리누르면 해당게시판으로
    @GET("home/category/{category}")
    suspend fun gethomecategory1(
        @Path("category") category: String
    ): List<rvhome2>

    @GET("home/category2/{category}")
   suspend fun gethomecategory2(
        @Path("category") category: String
    ): List<rvhome2>

    @GET("home/category3/{category}")
    suspend fun gethomecategory3(
        @Path("category") category: String
    ): List<rvhome2>

    //글쓰기저장버튼누르면 서버로 정보넘기기
    @POST("write")
    suspend fun postwrite(@Body body: writecontent)

    //회원가입
    @POST("register")
    suspend fun postregister(@Body body: person)

    //이메일주소
    @POST("mail")
    suspend fun postemail(@Body body: email): String

    //사원증사진보내기
    @Multipart
    @POST("image")
    fun sendImage(
        @Part imagefile: MultipartBody.Part,
        @Part("id") id: RequestBody
    ): Call<String>

    //로그인
    @POST("login")
    suspend fun postlogin(@Body body: login)

    //마이페이지-내포인트보여주기
    @GET("mypage/{id}")
    suspend fun getmypagecoin(
        @Path("id") id: String
    ):String

    //마이페이지-내글보여주기
    @GET("mywrites/{id}")
    suspend fun getmywrites(
        @Path("id") id: String
    ):List<rvhome2>

    //마이페이지_내글보여주기_숨기기버튼
    @POST("mywrites/{id}")
    suspend fun postmyhiddenwrites(
        @Path("id") id: String,
        @Body body: writecontent
    )

    //마이페이지_숨김게시판_글가져오기
    @GET("myhiddenpage")
    suspend fun getmyhiddenpage(): List<hiddendata>

    //마이페이지_숨김게시판_구입정보보내기
    @POST("myhiddenpage/{id}")
    suspend fun postboughthiddenpage(
        @Path("id") id: String,
        @Body body: writecontent
    )

    //비밀번호변경
    @POST("changepassword")
    suspend fun postchangepassword(
        @Body body: login
    )

}
```