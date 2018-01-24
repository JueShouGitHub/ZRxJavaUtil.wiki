Welcome to the ZRxJavaUtil wiki!

> ZRxjavaUtil 提供了一个"AES/CBC/PKCS5Padding"加密解密的 自定义ConverterFactory Retrofit转换工厂，
> 同时也包括retorfit提供的 GsonConverterFactory；

======

> 1、先定义一个service 比如

``` WeatherService service = MyApi.rxNoEncryRetrofit().create(WeatherService.class); ```
- 该service包含一个 getWeather() 方法

> 2、第二部 创建一个BaseObserver对象(BaseObserver 由框架提供)

``` 
BaseObserver<WeatherEntity> observer = new BaseObserver<WeatherEntity>(){
           @Override
           protected void onExecute(WeatherEntity weatherEntity) {
           
           }
}
```

> 3、建立订阅关系（ApiSubscribe 由框架提供）

``` ApiSubscribe.subscribe(service.getWeather(map),observer); ```

> 4、OK,这就完了。


