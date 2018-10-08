### Retrofit form 1: Singleton (using global configuration)

```java
        RxNet.getDefault().get(url).request()->
```

### Retrofit form 2: New instance (supports new custom configuration, supports the above three chain forms)

```java
        RxNet.get(url).request()->
```

### Difference between `New instance` and `Singleton` usage
- `New`    - Starts with `RxNet` instead of `RxNet.getDefault()`
- `Config` - Custom configuration, support for all configuration parameters such as `.connectTimeout(), .baseUrl(), .headers()`, only for this request.
