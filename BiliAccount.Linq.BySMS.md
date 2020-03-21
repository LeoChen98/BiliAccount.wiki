## 公开方法
方法名|返回类型|描述
---|--|--
[Login](#Login)|[Account](/LeoChen98/BiliAccount/wiki/BiliAccount#Account)|登录
[SendSMS](#SendSMS)|void|发送验证短信

***

## 公开方法
### Login
#### 原型
```C#
public static Account Login(string code, string tel)
```

#### 参数
参数名|类型|描述
---|--|--
code|string|短信验证码
tel|string|手机号

#### 错误
类名|描述
--|--
Core.BySMS.SMS_Login_Exception|登录错误

### SendSMS
#### 原型
```C#
public static void SendSMS(string tel)
```
#### 参数
参数名|类型|描述
---|--|--
tel|string|手机号

#### 错误
类名|描述
--|--
Exceptions.SMS_Send_Exception|短信发送错误
