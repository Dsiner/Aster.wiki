```java
public class App extends Application {

    @Override
    public void onCreate() {
        super.onCreate();
        // Init Aster
        Aster.init(getApplicationContext(), RetrofitModule.factory());

    }
}
```

Also, you can choose other integrated libraries.
</br></br>
HttpURLConnection:
```java
Aster.init(getApplicationContext(), HttpModule.factory());
```
or OkHttp3:
```java
Aster.init(getApplicationContext(), OkHttpModule.factory());
```
or Volley:
```java
Aster.init(getApplicationContext(), VolleyModule.factory());
```
or Custom:
```java
Aster.init(getApplicationContext(), new AppAsterModule());
```

#### AppAsterModule.class

```java
public class AppAsterModule extends RetrofitModule {

    @Override
    public void applyOptions(@NonNull Context context, @NonNull Config.Builder builder) {
        Map<String, String> headers = new HashMap<>();
        headers.put(API.CommonHeader.platform, "Android");
        headers.put(API.CommonHeader.appVersion, "v1.0.0");

        builder.baseUrl(API.API_BASE)
                .headers(headers)
                .headers(new HeadersInterceptor.OnHeadInterceptor() {
                    @Override
                    public void intercept(Map<String, String> heads) {
                        // Add a dynamic request header such as token
                        heads.put("token", "008");
                    }
                })
                .connectTimeout(10 * 1000)
                .readTimeout(10 * 1000)
                .writeTimeout(10 * 1000)
                .retryCount(3)
                .retryDelayMillis(2 * 1000)
                .sslSocketFactory(SSLUtil.getSslSocketFactory(null, null, null))
                .log("RetrofitLog Back = ", Config.Level.BODY)
                .debug(true)
                .build();
    }
}
```

