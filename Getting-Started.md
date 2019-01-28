Maven:
```xml
<dependency>
  <groupId>com.dsiner.lib</groupId>
  <artifactId>aster</artifactId>
  <version>1.0.2</version>
</dependency>
```
or Gradle:
```groovy
    implementation 'com.dsiner.lib:aster:1.0.2'
    implementation 'com.dsiner.lib:aster-adapter-http:1.0.2'
    implementation 'com.dsiner.lib:aster-adapter-okhttp3:1.0.3'
    implementation 'com.dsiner.lib:aster-adapter-retrofit:1.0.2'
```
or Gradle(OkHttp3 lite):
```groovy
    implementation 'com.dsiner.lib:aster:1.0.2'
    implementation 'com.dsiner.lib:aster-adapter-okhttp3:1.0.3'
```
or Gradle(Retrofit2 lite):
```groovy
    implementation 'com.dsiner.lib:aster:1.0.2'
    implementation 'com.dsiner.lib:aster-adapter-okhttp3:1.0.3'
    implementation 'com.dsiner.lib:aster-adapter-retrofit:1.0.2'
```
or Gradle(HttpURLConnection lite):
```groovy
    implementation 'com.dsiner.lib:aster:1.0.2'
    implementation 'com.dsiner.lib:aster-adapter-http:1.0.2'
```

or:
If you need or would prefer to use a different version of the library you should exclude "xx.xx.xx" from your dependency in your build.gradle file.
For example:

```groovy
dependencies {
    implementation('com.dsiner.lib:aster:1.0.2', {
        exclude group: 'com.dsiner.lib:aster', module: 'aster-base'
    })
    // Base
    implementation('com.dsiner.lib:aster-base:1.0.0', {
        exclude group: 'com.google.code.gson', module: 'gson'
    })
    implementation 'com.google.code.gson:gson:2.7.0'

    // Adapter - OkHttp
    implementation('com.dsiner.lib:aster-adapter-okhttp3:1.0.3', {
        exclude group: 'com.squareup.okhttp3', module: 'okhttp'
        exclude group: 'com.squareup.okhttp3', module: 'logging-interceptor'
    })
    implementation 'com.squareup.okhttp3:okhttp:3.8.0'
    implementation 'com.squareup.okhttp3:logging-interceptor:3.8.0'

    // Adapter - Retrofit
    implementation('com.dsiner.lib:aster-adapter-retrofit:1.0.2', {
        exclude group: 'io.reactivex.rxjava2', module: 'rxjava'
        exclude group: 'io.reactivex.rxjava2', module: 'rxandroid'
        exclude group: 'com.squareup.retrofit2', module: 'retrofit'
        exclude group: 'com.squareup.retrofit2', module: 'adapter-rxjava2'
        exclude group: 'com.squareup.retrofit2', module: 'converter-gson'
        exclude group: 'com.squareup.retrofit2', module: 'converter-scalars'
    })
    implementation 'io.reactivex.rxjava2:rxjava:2.1.0'
    implementation 'io.reactivex.rxjava2:rxandroid:2.0.1'
    implementation 'com.squareup.retrofit2:retrofit:2.3.0'
    implementation 'com.squareup.retrofit2:adapter-rxjava2:2.3.0'
    implementation 'com.squareup.retrofit2:converter-gson:2.3.0'
    implementation 'com.squareup.retrofit2:converter-scalars:2.3.0'
}
```
