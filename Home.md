[![License](https://img.shields.io/badge/license-Apache%202-green.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![API](https://img.shields.io/badge/API-9%2B-green.svg?style=flat)](https://android-arsenal.com/api?level=9)
[![Download](https://api.bintray.com/packages/dsiner/maven/aster/images/download.svg) ](https://bintray.com/dsiner/maven/aster/_latestVersion)

> A network request library based on `HttpURLConnection` + `OkHttp3` + `Volley` + `Retrofit2` + `RxJava2`

## Integration libraries
* HttpURLConnection
* OkHttp3
* Volley
    * HttpURLConnection
    * HttpClient
    * OkHttp3
* Retrofit

## Features
- You can switch clients from HttpURLConnection or OkHttp3 or Volley or Retrofit2.
- `1` chain, completely chained `.func0().func1().func2()...`, `Adaptive`, `Jane`.
- `2` Client forms (`Singleton` global configuration, ` New instance ` fully custom configuration).
- `3` chained form, fully expanded.

## Support
- [x] Supports Get, Post, Head, Options, Put, Patch, Delete Request Protocol.
- [x] Support file download, progress callback.
- [x] Support file upload, progress callback.
- [x] Support for adding fixed header headers, dynamic header headers.
- [x] Support failure retry mechanism, can specify retry times, retry interval.
- [x] Support Tag, Cancel Data Request, Unsubscribe.
