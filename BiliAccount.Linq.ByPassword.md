## 公开方法
方法名|返回类型|描述
---|--|--
[IsTokenAvailable](#IsTokenAvailable)|bool|检查token可用性
[LoginByPassword](#LoginByPassword)|[Account](/LeoChen98/BiliAccount/wiki/BiliAccount#Account)|用账号密码登录
[LoginByPasswordWithCaptcha](#LoginByPasswordWithCaptcha)|void|登录（带验证码。在当前版本api中已鲜见图片验证码，该方法已弃用。）
[RefreshToken](#RefreshToken)|System.DateTime?|token续期
[Revoke](#Revoke)|void|注销登录
[SSO](#SSO)|object[]|SSO

***

## 公开方法
### IsTokenAvailable
#### 原型
```C#
public static bool IsTokenAvailable(string access_token)
```
#### 参数
参数名|类型|描述
---|--|--
access_token|string|AccessToken

#### 返回值
bool
Token是否可用

### LoginByPassword
#### 原型
```C#
public static Account LoginByPassword(string username, string password)
```
#### 参数
参数名|类型|描述
---|--|--
username|string|账号登录名
password|string|密码

#### 返回值
[Account](/LeoChen98/BiliAccount/wiki/BiliAccount#Account)
账号信息实例

### LoginByPasswordWithCaptcha（已弃用）
#### 原型
```C#
[Obsolete("在当前版本api中已鲜见图片验证码，该方法已弃用。")]
public static void LoginByPasswordWithCaptcha(string Captcha, ref Account account)
```
#### 参数
参数名|类型|描述
---|--|--
Captcha|string|验证码字符串
`ref` account|[Account](/LeoChen98/BiliAccount/wiki/BiliAccount#Account)|账号信息实例

### RefreshToken
#### 原型
```C#
public static DateTime? RefreshToken(string access_token, string refresh_token)
```
#### 参数
参数名|类型|描述
---|--|--
access_token|string|AccessToken
refresh_token|string|AccessToken

#### 返回值
System.DateTime?
新的Token过期时间

### Revoke
#### 原型
```C#
public static void Revoke(ref Account account)
```

#### 参数
参数名|类型|描述
---|--|--
`ref` account|[Account](/LeoChen98/BiliAccount/wiki/BiliAccount#Acount)|账号实例

#### 错误
类名|描述
--|--
[Exceptions.Revoke_Exception](/LeoChen98/BiliAccount/wiki/BiliAccount.Exceptions)|注销错误

#### 说明
注销成功后返回一个`new` [Account](/LeoChen98/BiliAccount/wiki/BiliAccount#Acount)

### SSO
#### 原型
```C#
public static object[] SSO(string access_token)
```
#### 参数
参数名|类型|描述
---|--|--
access_token|string|AccessToken

#### 返回值
object[]

索引|类型|描述
--|--|--
0|string|Cookies字符串（相当于[Account](/LeoChen98/BiliAccount/wiki/BiliAccount#Account)的`strCookies`）
1|string|csrf值（相当于[Account](/LeoChen98/BiliAccount/wiki/BiliAccount#Account)的`CsrfToken`）
2|System.DateTime|过期时间（相当于[Account](/LeoChen98/BiliAccount/wiki/BiliAccount#Account)的`Expires_Cookies`）
3|System.Net.CookieCollection|Cookies集合实例（相当于[Account](/LeoChen98/BiliAccount/wiki/BiliAccount#Account)的`Cookies`）
