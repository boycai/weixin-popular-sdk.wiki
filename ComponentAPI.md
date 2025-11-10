### 介绍
ComponentAPI适用于公众号第三方平台开发
[官方文档・授权流程技术说明](https://open.weixin.qq.com/cgi-bin/showdocument?action=dir_list&t=resource/res_list&verify=1&id=open1453779503&token=&lang=zh_CN)

### 方法说明
- **componentloginpage**  
**授权流程**：生成步骤2中授权页的URL

- **api\_component\_token**  
**授权流程**：获取公众号第三方平台(component\_access\_token)，即令牌

- **api\_create\_preauthcode**  
**授权流程**：根据令牌(component\_access\_token)获取预授权码(pre\_auth\_code)
- **api\_query\_auth**  
**授权流程**：获取公众号的接口调用凭据(authorizer\_access\_token)和授权信息(authorization\_info)

- **api\_authorizer\_token**  
**授权流程**：根据公众号的接口调用凭据刷新令牌(authorizer\_refresh\_token)获取公众号的接口调用凭据(authorizer\_access\_token)  
**使用场景**：定时刷新公众号的接口调用凭据

- **api\_get\_authorizer\_info**  
根据公众号的接口调用凭据获取公众号的基本信息

- **api\_get\_authorizer\_option**  
获取公众号的选项信息
- **api\_set\_authorizer\_option**  
设置公众号的选项信息
- **clear_quota**  
接口调用次数清零接口