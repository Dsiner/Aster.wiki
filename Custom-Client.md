#### Define

```java
public class Client {
    public static RxNet.Singleton getTypeA() {
        return TypeA.INSTANCE;
    }

    private static class TypeA {
        private final static RxNet.Singleton INSTANCE = new RxNet.Singleton() {
            private Retrofit clientDefault = RetrofitClient.getRetrofit(new HttpConfig()
                    .baseUrl("https://www.microsoft.com/")
                    .headers(new HeadersInterceptor.OnHeadInterceptor() {
                        @Override
                        public void intercept(Request.Builder builder) {
                            // Add a dynamic request header such as token
                            builder.addHeader("token", "008");
                        }
                    })
                    .connectTimeout(10 * 1000)
                    .readTimeout(10 * 1000)
                    .writeTimeout(10 * 1000)
                    .retryCount(3)
                    .retryDelayMillis(2 * 1000)
                    .sslSocketFactory(SSLUtil.getSslSocketFactory(null, null, null)), true);
            private Retrofit clientTransfer = RetrofitClient.getRetrofit(new HttpConfig()
                    .baseUrl("https://www.microsoft.com/")
                    .connectTimeout(10 * 1000)
                    .readTimeout(10 * 1000)
                    .writeTimeout(10 * 1000)
                    .retryCount(3)
                    .retryDelayMillis(2 * 1000)
                    .sslSocketFactory(SSLUtil.getSslSocketFactory(null, null, null)), false);

            private Retrofit getClientDefault() {
                return clientDefault;
            }

            private Retrofit getClientTransfer() {
                return clientTransfer;
            }

            @Override
            public GetRequest.Singleton get(String url) {
                return new GetRequest.Singleton(url) {
                    @Override
                    protected Retrofit getClient() {
                        return getClientDefault();
                    }
                };
            }

            @Override
            public GetRequest.Singleton get(String url, Map<String, String> params) {
                return new GetRequest.Singleton(url, params) {
                    @Override
                    protected Retrofit getClient() {
                        return getClientDefault();
                    }
                };
            }

            @Override
            public PostRequest.Singleton post(String url) {
                return new PostRequest.Singleton(url) {
                    @Override
                    protected Retrofit getClient() {
                        return getClientDefault();
                    }
                };
            }

            @Override
            public PostRequest.Singleton post(String url, Map<String, String> params) {
                return new PostRequest.Singleton(url, params) {
                    @Override
                    protected Retrofit getClient() {
                        return getClientDefault();
                    }
                };
            }

            @Override
            public HeadRequest.Singleton head(String url, Map<String, String> params) {
                return new HeadRequest.Singleton(url, params) {
                    @Override
                    protected Retrofit getClient() {
                        return getClientDefault();
                    }
                };
            }

            @Override
            public OptionRequest.Singleton options(String url, Map<String, String> params) {
                return new OptionRequest.Singleton(url, params) {
                    @Override
                    protected Retrofit getClient() {
                        return getClientDefault();
                    }
                };
            }

            @Override
            public PutRequest.Singleton put(String url, Map<String, String> params) {
                return new PutRequest.Singleton(url, params) {
                    @Override
                    protected Retrofit getClient() {
                        return getClientDefault();
                    }
                };
            }

            @Override
            public PatchRequest.Singleton patch(String url, Map<String, String> params) {
                return new PatchRequest.Singleton(url, params) {
                    @Override
                    protected Retrofit getClient() {
                        return getClientDefault();
                    }
                };
            }

            @Override
            public DeleteRequest.Singleton delete(String url, Map<String, String> params) {
                return new DeleteRequest.Singleton(url, params) {
                    @Override
                    protected Retrofit getClient() {
                        return getClientDefault();
                    }
                };
            }

            @Override
            public DownloadRequest.Singleton download(String url) {
                return new DownloadRequest.Singleton(url) {
                    @Override
                    protected Retrofit getClient() {
                        return getClientTransfer();
                    }
                };
            }

            @Override
            public DownloadRequest.Singleton download(String url, Map<String, String> params) {
                return new DownloadRequest.Singleton(url, params) {
                    @Override
                    protected Retrofit getClient() {
                        return getClientTransfer();
                    }
                };
            }

            @Override
            public UploadRequest.Singleton upload(String url) {
                return new UploadRequest.Singleton(url) {
                    @Override
                    protected Retrofit getClient() {
                        return getClientTransfer();
                    }
                };
            }
        };
    }
}
```

#### Use

```java
        Client.getTypeA().get("https://www.microsoft.com/")
                .request(new SimpleCallback<String>() {
                    @Override
                    public void onSuccess(String response) {

                    }

                    @Override
                    public void onError(Throwable e) {

                    }
                });
```