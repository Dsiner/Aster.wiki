```java
public class App extends Application {

    @Override
    public void onCreate() {
        super.onCreate();
        Map<String, String> headers = new HashMap<>();
        headers.put(API.CommonHeader.platform, "Android");
        headers.put(API.CommonHeader.app_version, "v1.0.0");

        RxNet.init()
                .baseUrl(API.API_BASE)
                .headers(headers)
                .headers((OnHeadInterceptor) (builder) -> {
                        // Add a dynamic request header such as token
                        builder.addHeader("token", "008");
                })
                .connectTimeout(10 * 1000)
                .readTimeout(10 * 1000)
                .writeTimeout(10 * 1000)
                .retryCount(3)
                .retryDelayMillis(2 * 1000)
                .sslSocketFactory(SSLUtil.getSslSocketFactory(null, null, null))
                .setLog("RetrofitLog Back = ", HttpLoggingInterceptor.Level.BODY)
                .setDebug(true)
                .build();
    }
}
```
