weixin-popular
==============

## 使用建议
先查看官方文档，理解交互逻辑，再查看下文的 example。

==============

weixin-popular 已支持的微信平台

* 公众平台（订阅号、服务号、小程序）
* 开放平台（网页应用、移动应用、公众号第三方平台开发）
* 商户平台 （支付）
* 服务商平台（代支付）

## maven
```xml
<dependency>
  <groupId>io.github.boycai</groupId>
  <artifactId>weixin-popular</artifactId>
  <version>2.8.19</version>
</dependency>
```
* [升级注意事项](https://github.com/boycai/weixin-popular-skd/wiki/jar_update)

## API 列表
* [TokenAPI](https://github.com/boycai/weixin-popular-skd/wiki/TokenAPI) access_token 获取
* [MediaAPI](https://github.com/boycai/weixin-popular-skd/wiki/MediaAPI) 多媒体上传下载(临时素材)
* [MaterialAPI](https://github.com/boycai/weixin-popular-skd/wiki/MaterialAPI) 永久素材
* [MenuAPI](https://github.com/boycai/weixin-popular-skd/wiki/MenuAPI) 菜单、个性化菜单
* [MessageAPI](https://github.com/boycai/weixin-popular-skd/wiki/MessageAPI) 信息发送（客服消息、群发消息、模板消息）
* [PayMchAPI](https://github.com/boycai/weixin-popular-skd/wiki/PayMchAPI) 支付订单、红包、企业付款、代扣费(商户平台版)
* [QrcodeAPI](https://github.com/boycai/weixin-popular-skd/wiki/QrcodeAPI) 二维码
* [SnsAPI](https://github.com/boycai/weixin-popular-skd/wiki/SnsAPI) 网签授权
* [UserAPI](https://github.com/boycai/weixin-popular-skd/wiki/UserAPI) 用户管理、分组、标签、黑名单
* [ShorturlAPI](https://github.com/boycai/weixin-popular-skd/wiki/ShorturlAPI) 长链接转短链接
* [TicketAPI](https://github.com/boycai/weixin-popular-skd/wiki/TicketAPI) JSAPI ticket
* [ComponentAPI](https://github.com/boycai/weixin-popular-skd/wiki/ComponentAPI) 第三方平台开发
* [CallbackipAPI](https://github.com/boycai/weixin-popular-skd/wiki/CallbackipAPI) 获取微信服务器IP地址
* [ClearQuotaAPI](https://github.com/boycai/weixin-popular-skd/wiki/ClearQuotaAPI) 接口调用频次清零
* [PoiAPI](https://github.com/boycai/weixin-popular-skd/wiki/PoiAPI) 微信门店 @Moyq5 (贡献)
* [CardAPI](https://github.com/boycai/weixin-popular-skd/wiki/CardAPI) 微信卡券 @Moyq5 (贡献)
* [ShakearoundAPI](https://github.com/boycai/weixin-popular-skd/wiki/ShakearoundAPI) 微信摇一摇周边 @Moyq5 (贡献)
* [DatacubeAPI](https://github.com/boycai/weixin-popular-skd/wiki/DataCubeAPI) 数据统计 @Moyq5 (贡献)
* [CustomserviceAPI](https://github.com/boycai/weixin-popular-skd/wiki/CustomserviceAPI) 客服功能  @ConciseA (贡献)
* [WxaAPI](https://github.com/boycai/weixin-popular-skd/wiki/WxaAPI) 微信小程序
* [WxopenAPI](https://github.com/boycai/weixin-popular-skd/wiki/WxopenAPI) 微信小程序
* [CommentAPI](https://github.com/boycai/weixin-popular-skd/wiki/CommentAPI) 文章评论留言
* [OpenAPI](https://github.com/boycai/weixin-popular-skd/wiki/OpenAPI) 微信开放平台帐号管理

### 待开发API
* [BizwifiAPI](https://github.com/boycai/weixin-popular-skd/wiki/BizwifiAPI) 微信连Wi-Fi
* [MerchantAPI](https://github.com/boycai/weixin-popular-skd/wiki/MerchantAPI) 微信小店
* [ScanAPI](https://github.com/boycai/weixin-popular-skd/wiki/ScanAPI) 微信扫一扫
* [SemanticAPI](https://github.com/boycai/weixin-popular-skd/wiki/SemanticAPI) 微信智能
* [DeviceAPI](https://github.com/boycai/weixin-popular-skd/wiki/DeviceAPI) 设备功能

## API调用模式
* [调用模式](https://github.com/boycai/weixin-popular-skd/wiki/API调用模式)

## EMOJI 表情
* :four_leaf_clover: [API 使用](https://github.com/boycai/weixin-popular-skd/wiki/emoji_api)
* :palm_tree: [页面 使用](https://github.com/boycai/weixin-popular-skd/wiki/emoji_web)
* :tiger: [EmojiUtil](https://github.com/boycai/weixin-popular-skd/wiki/emoji_tool)

## 日志记录
* 2.7.0+ 版本后增加日志记录
* API 日志记录,info 级别。
* 日志基于slf4j,请选择依赖合适的slf4j实现包。

## 工具类
* PayUtil         支付工具类，生成JS支付，原生支付
* SignatureUtil   签权生成、验证
* XMLConverUtil   XML 对象转换（JAXB）
* JsUtil          JsAPI config,chooseWXPay JSON生成
* WxaUtil		     小程序用户信息解密、校验

## example
* [消息事件接收](https://github.com/boycai/weixin-popular-skd/wiki/消息事件接收)
* [消息事件接收(加密)](https://github.com/boycai/weixin-popular-skd/wiki/消息事件接收(加密))
* [微信支付](https://github.com/boycai/weixin-popular-skd/wiki/微信支付MCH)
* [微信退款](https://github.com/boycai/weixin-popular-skd/wiki/微信退款MCH)

## support
* [TokenManager token 自动刷新](https://github.com/boycai/weixin-popular-skd/wiki/TokenManager-token-自动刷新)
* [TicketManager ticket 自动刷新](https://github.com/boycai/weixin-popular-skd/wiki/TicketManager-ticket-自动刷新)
* [设置API HttpClient 请求池大小](https://github.com/boycai/weixin-popular-skd/wiki/设置API%20HttpClient%20请求池大小)
* [设置API HttpClient 超时及异常重试](https://github.com/boycai/weixin-popular-skd/wiki/超时及异常重试)
* [设置API MCH KeyStore](https://github.com/boycai/weixin-popular-skd/wiki/设置API%20MCH%20KeyStore)
* [排除重复的异步通知](https://github.com/boycai/weixin-popular-skd/wiki/排除重复的异步通知)

## 参考资料
* [微信公众平台开发者文档](http://mp.weixin.qq.com/wiki/index.php)
* [微信商户服务中心](http://mp.weixin.qq.com/cgi-bin/readtemplate?t=business/faq_tmpl&lang=zh_CN)
* [微信支付商户平台开发者文档](http://mch.weixin.qq.com/wiki/doc/api/index.html)
* [微信支付H5](https://pay.weixin.qq.com/wiki/doc/api/wap.php)
* [微信支付代扣费](https://pay.weixin.qq.com/wiki/doc/api/pap.php?chapter=17_1)
* [微信支付服务商平台开发者文档](https://pay.weixin.qq.com/wiki/doc/api/sl.html)
* [微信支付单品优惠](https://pay.weixin.qq.com/wiki/doc/api/danpin.php?chapter=9_201&index=3)
* [微信开放平台（公众号第三方平台开发）](https://open.weixin.qq.com/cgi-bin/showdocument?action=dir_list&t=resource/res_list&verify=1&lang=zh_CN)
* [微信小程序开发文档](https://mp.weixin.qq.com/debug/wxadoc/dev/index.html)
