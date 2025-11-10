#### token 自动刷新初始化 间隔118分钟

```java
//调用一次即可
package io.github.boycai.weixin.popular.example;

import io.github.boycai.weixin.popular.support.WeixinManager;
import io.github.boycai.weixin.popular.support.config.WxAppConfig;
import io.github.boycai.weixin.popular.support.config.WxMaConfig;
import io.github.boycai.weixin.popular.support.config.WxPayConfig;

import javax.servlet.ServletContextEvent;
import javax.servlet.ServletContextListener;

public class WeixinManagerListener implements ServletContextListener {

    @Override
    public void contextInitialized(ServletContextEvent sce) {
        //WEB容器 初始化时调用

        // SDK初始化 - 使用内存作为缓存
        WeixinManager.initUseMemoryCacheStore();
        // SDK初始化 - 自定义缓存实现
        // WeixinManager.init(new MyWxCacheProvider());
        // WeixinManager.init(new WxCacheProvider() {
        //     @Override
        //     public String get(String key) {
        //         return (String) redisTemplate.opsForValue().get(key);
        //     }
        //     ...
        // });

        // 加载微信配置文件
        // 方式一：使用配置文件 [classpath:weixin-config.yml or classpath:config/weixin-config.yml]
        loadWeixinConfigFile();
        // 方式二：使用自定义配置
        // loadWeixinConfigCustom();
    }

    private static void loadWeixinConfigFile() {
        // 加载微信配置文件
        WeixinManager.loadWeixinConfig();
    }

    private static void loadWeixinConfigCustom() {
        // 微信公众号、小程序配置
        // WxAppConfig appConfig = new WxMpConfig();// 公众号
        WxAppConfig appConfig = new WxMaConfig();// 小程序
        appConfig.setAppId("appid");
        appConfig.setSecret("secret");
        appConfig.setMchId("mchid");
        appConfig.setToken("token");
        appConfig.setAesKey("aeskey");

        // 微信商户配置
        WxPayConfig payConfig = new WxPayConfig();
        payConfig.setMchId("mchid");
        payConfig.setMchKey("mchkey");
        payConfig.setKeyPath("apiclient_key.pem");
        payConfig.setMchV3Key("mchv3key");
        payConfig.setPemCertPath("apiclient_cert.pem");
        payConfig.setPemKeyPath("apiclient_key.pem");
        // 缓存配置
        WeixinManager.addAppConfig(appConfig);
        WeixinManager.addPayConfig(payConfig);
    }

    @Override
    public void contextDestroyed(ServletContextEvent sce) {
        //WEB容器  关闭时调用
        // WeixinManager.destroyed();
    }
}

```


#### 获取 微信配置 适用于单一微信号
```java
WeixinManager.getAppConfigs().get(0);
WeixinManager.getFirstAppConfig(WxAppType.WXMA);
```

#### 获取 access_token、ticket
```java
String accessToken = WeixinManager.getToken(appid);
String jsapiTicket = WeixinManager.getJsapiTicket(appid);
String wxCardTicket = WeixinManager.getWxCardTicket(appid);
```
