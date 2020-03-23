## 私有属性
属性名|类型|描述
---|--|--
TimeStamp|long|Unix时间戳

## 公开方法
方法名|返回类型|描述
---|--|--
[DoLogin](#DoLogin)|void|登录
[DoLoginWithCatpcha](#DoLoginWithCatpcha)|void|登录（带验证码。在当前版本api中已鲜见图片验证码，该方法已弃用。）
[GetCaptcha](#GetCaptcha)|System.Drawing.Bitmap|获取/刷新验证码图片（在当前版本api中已鲜见图片验证码，该方法已弃用。）
[EncryptPwd](#EncryptPwd)|string|密码加密
[GetKey](#GetKey)|void|获取key
[IsTokenAvailable](#IsTokenAvailable)|bool|检查token可用性
[RefreshToken](#RefreshToken)|System.DateTime?|token续期
[Revoke](#Revoke)|void|注销登录
[SSO](#SSO)|object[]|SSO换取Cookies

## 私有方法
方法名|返回类型|描述
---|--|--
[GetMD5](#GetMD5)|string|获取字符串md5
[GetSign](#GetSign)|string|获取参数签名
[LoginSuccess](#LoginSuccess)|void|初步登录成功判断
[UrlEncode](#UrlEncode)|string|UrlEncode

## 私有类
类名|描述
--|--
DoLogin_DataTemplete|登录数据模板
GetKey_DataTemplete|GetKey返回值的数据模板
IsTokenAvailable_DataTemplete|检查token可用性数据模板
RefreshToken_DataTemplete|token续期数据模板

***

## 公开方法
### DoLogin
#### 原型
```C#
public static void DoLogin(ref Account account)
```
#### 参数
参数名|类型|描述
---|--|--
`ref` account|[Account](/LeoChen98/BiliAccount/wiki/BiliAccount#Account)|账号信息实例

### DoLoginWithCatpcha（已弃用）
#### 原型
```C#
[Obsolete("在当前版本api中已鲜见图片验证码，该方法已弃用。")]
public static void DoLoginWithCatpcha(string captcha, ref Account account)
```

#### 参数
参数名|类型|描述
---|--|--
captcha|string|验证码字符
`ref` account|[Account](/LeoChen98/BiliAccount/wiki/BiliAccount#Account)|账号信息实例

### GetCaptcha（已弃用）
#### 原型
```C#
[Obsolete("在当前版本api中已鲜见图片验证码，该方法已弃用。")]
public static Bitmap GetCaptcha(ref Account account)
```

#### 参数
参数名|类型|描述
---|--|--
`ref` account|[Account](/LeoChen98/BiliAccount/wiki/BiliAccount#Account)|账号信息实例

#### 返回值
System.Drawing.Bitmap
验证码图片

### EncryptPwd
#### 原型
```C#
public static string EncryptPwd(string password, string key, string hash)
```

#### 参数
参数名|类型|描述
---|--|--
password|string|账号信息实例
key|string|key
hash|string|hash

#### 返回值
string
加密后的密码

### GetKey
#### 原型
```C#
public static void GetKey(out string hash, out string key, out CookieCollection cookies)
```

#### 参数
参数名|类型|描述
---|--|--
`out` hash|string|输出hash
`out` key|string|输出key
`out` CookieCollection|System.Net.CookieCollection|输出cookies集合实例

### IsTokenAvailable
#### 原型
```C#
public static bool IsTokenAvailable(string access_token)
```

#### 参数
参数名|类型|描述
---|--|--
access_token|bool|AccessToken

#### 返回值
bool AccessToken是否可用

### RefreshToken
#### 原型
```C#
public static DateTime? RefreshToken(string access_token, string refresh_token)
```

#### 参数
参数名|类型|描述
---|--|--
access_token|string|AccessToken
refresh_token|string|RefreshToken

#### 返回值
System.DateTime?
新的AccessToken过期时间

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

## 私有方法
### GetMD5
#### 原型
```C#
private static string GetMD5(string str)
```

#### 参数
参数名|类型|描述
---|--|--
str|string|要获取MD5的字符串

#### 返回值
string
MD5字符串

### GetSign
#### 原型
```C#
private static string GetSign(string strReq)
```

#### 参数
参数名|类型|描述
---|--|--
strReq|string|请求字符串

#### 返回值
string
签名字符串

### LoginSuccess
#### 原型
```C#
private static void LoginSuccess(DoLogin_DataTemplete obj, ref Account account)
```

#### 参数
参数名|类型|描述
---|--|--
obj|DoLogin_DataTemplete|登录返回数据体
`ref` account|[Account](/LeoChen98/BiliAccount/wiki/BiliAccount#Account)|账号信息实例

### UrlEncode
#### 原型
```C#
private static string UrlEncode(string str)
```

#### 参数
参数名|类型|描述
---|--|--
str|string|要urlencode的字符串

#### 返回值
string
urlencode后的字符串
