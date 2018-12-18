```java
        Aster.upload(url)
                .connectTimeout(60 * 1000)
                .readTimeout(60 * 1000)
                .writeTimeout(60 * 1000)
                .retryCount(3)
                .retryDelayMillis(1000)
                .addImageFile("androidPicFile", file, new ProgressCallback() {
                    @Override
                    public void onStart() { }

                    @Override
                    public void onProgress(long currentLength, long totalLength) { }

                    @Override
                    public void onSuccess() { }

                    @Override
                    public void onError(Throwable e) { }

                    @Override
                    public void onCancel() { }
                }).request();
```