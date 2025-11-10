#### MCH 退款申请API HttpClient私钥设置

微信支付中 的退款、红包等API需要双向安全认证。LocalHttpClient.initMchKeyStore的作用是初始化相应的HttpClient,在程序初始化的时候调用一次即可。如果没有使用PayMchAPI 中退款等功能，不用调用该方法。

```java

//2.4.4 版本后可用
//mch_id  商户号 
//keyStoreFilePath 下载后的apiclient_cert.p12 文件路径 
 
//初始化MCH HttpClient KeyStore,仅需要调用一次。
LocalHttpClient.initMchKeyStore(mch_id,keyStoreFilePath);


```