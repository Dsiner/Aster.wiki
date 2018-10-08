```java
        RxNet.upload(url)
                .connectTimeout(60 * 1000)
                .readTimeout(60 * 1000)
                .writeTimeout(60 * 1000)
                .retryCount(3)
                .retryDelayMillis(1000)
                .addFile("File", file)
                .request(new UploadCallback() {
                    @Override
                    public void onProgress(long currentLength, long totalLength) {
                        ...do something in main thread
                    }

                    @Override
                    public void onError(Throwable e) {
                        ...do something in main thread
                    }

                    @Override
                    public void onComplete() {
                        ...do something in main thread
                    }
                });
```