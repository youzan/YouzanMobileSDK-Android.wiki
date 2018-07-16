<!-- TOC -->

- [WebUtil.isYouzanPage(String url)](#webutilisyouzanpagestring-url)
- [WebUtil.isYouzanHost(String host)](#webutilisyouzanhoststring-host)
- [WebUtil.sync(Context context, YouzanToken token)](#webutilsynccontext-context-youzantoken-token)
- [WebUtil.isTokenInactive(String code)](#webutilistokeninactivestring-code)
- [YouzanSDK.isDebug(boolean debug)](#youzansdkisdebugboolean-debug)
- [YouzanSDK.userLogout(Context context)](#youzansdkuserlogoutcontext-context)

<!-- /TOC -->

# WebUtil.isYouzanPage(String url)
> 判断给定的链接是否为有赞页面
>
> 返回: true表示属于有赞页面

# WebUtil.isYouzanHost(String host)
> 判断给定的域名是否属于有赞
>
> 返回: true表示域名属于有赞

# WebUtil.sync(Context context, YouzanToken token)
> 回传认证信息
>
> 全局调用, 可用于提前完成认证信息同步优化体验.

# WebUtil.isTokenInactive(String code)
> 当访问有赞服务端API返回错误码(code), 判断该错误码是否标识当前错误是由于认证信息(token)无效造成的.

# YouzanSDK.isDebug(boolean debug)
> 开启调试模式
>
> 入参debug:true标识开启

# YouzanSDK.userLogout(Context context)
> 本地操作清空当前用户的信息
>
> 在三方App内发生用户切换或用户退出的时, 为了避免出现客户信息混乱, 请务必登出有赞用户角色.
