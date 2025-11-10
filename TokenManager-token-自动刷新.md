#### token 自动刷新初始化 间隔118分钟
```java
//调用一次即可
package weixin.popular.example;

import javax.servlet.ServletContextEvent;
import javax.servlet.ServletContextListener;

import weixin.popular.support.TokenManager;

public class TokenManagerListener implements ServletContextListener{

	@Override
	public void contextInitialized(ServletContextEvent sce) {
		//WEB容器 初始化时调用
		TokenManager.setDaemon(false);
		TokenManager.init("appid", "secret");
	}

	@Override
	public void contextDestroyed(ServletContextEvent sce) {
		//WEB容器  关闭时调用
		TokenManager.destroyed();
	}
}

```

#### 获取 token
```java
TokenManager.getToken(appid);
```

#### 获取 token 适用于单一微信号
```java
TokenManager.getDefaultToken();
```