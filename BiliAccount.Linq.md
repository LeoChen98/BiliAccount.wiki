# 命名空间结构
<table>
  <thead>
    <td>文件</td>
    <td>类名</td>
    <td>关键字</td>
    <td>描述</td>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2">Linq.cs</td>
      <td><a href="#ByPassword">ByPassword</a></td>
      <td>public</td>
      <td>通过密码登录实现</td>
    </tr>
    <tr>
      <td><a href="#ByQrCode">ByQrCode</a></td>
      <td>public</td>
      <td>通过二维码登录实现</td>
    </tr>
  </tbody>
</table>

# ByPassword
## 公开方法
方法名|返回类型|描述
---|--|--
[IsTokenAvailable](#IsTokenAvailable)|bool|检查token可用性
[LoginByPassword](#LoginByPassword)|[Account](/LeoChen98/BiliAccount/wiki/BiliAccount#Account)|用账号密码登录
[LoginByPasswordWithCaptcha](#LoginByPasswordWithCaptcha)|void|带验证码的账号密码登录
[RefreshToken](#RefreshToken)|System.DateTime?|token续期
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

### LoginByPasswordWithCaptcha
#### 原型
```C#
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

# ByQrCode
## 公开委托
方法名|返回类型|描述
---|--|--
[QrCodeRefresh_Handle](#QrCodeRefresh_Handle)|void|二维码刷新处理程序
[QrCodeStatus_Changed_Handle](#QrCodeStatus_Changed_Handle)|void|二维码登录状态变更处理程序

## 公开事件
事件名|类型|描述
---|--|--
QrCodeRefresh|QrCodeRefresh_Handle|二维码刷新事件
QrCodeStatus_Changed|QrCodeStatus_Changed_Handle|二维码登录状态变更事件

## 公开枚举
枚举名|描述
---|--
[QrCodeStatus](#QrCodeStatus)|二维码登录状态枚举

## 公开方法
方法名|返回类型|描述
---|--|--
[CancelLogin](#CancelLogin)|void|取消登录
[DeleteObject](#DeleteObject)|bool|删除对象
[GetQrCodeImageSource](#GetQrCodeImageSource)|System.Windows.Media.ImageSource|获取WPF显示用的ImageSource<br/>`.net standard`和`.net core`下无此方法
[LoginByQrCode](#LoginByQrCode)|System.Drawing.Bitmap|用二维码登录

## 内部方法
方法名|返回类型|描述
---|--|--
[RaiseQrCodeRefresh](#RaiseQrCodeRefresh)|void|调起二维码刷新
[RaiseQrCodeStatus_Changed](#RaiseQrCodeStatus_Changed)|void|调起二维码登录状态变更

***

## 公开委托
### QrCodeRefresh_Handle
#### 原型
```C#
public delegate void QrCodeRefresh_Handle(Bitmap newQrCode);
```
#### 参数
参数名|类型|描述
---|--|--
newQrCode|System.Drawing.Bitmap|新二维码

### QrCodeStatus_Changed_Handle
#### 原型
```C#
public delegate void QrCodeStatus_Changed_Handle(QrCodeStatus status, Account account = null);
```
#### 参数
参数名|类型|描述
---|--|--
status|[QrCodeStatus](#QrCodeStatus)|二维码状态
account|[Account](/LeoChen98/BiliAccount/wiki/BiliAccount#Account)|登录成功时有值，账号信息实例

## 公开枚举
### QrCodeStatus
枚举名|值|描述
---|-|--
Wating|0|等待扫描
Scaned|1|等待确认
Success|2|登录成功

## 公开方法
### CancelLogin
#### 原型
```C#
public static void CancelLogin()
```

### DeleteObject
#### 原型
```C#
[System.Runtime.InteropServices.DllImport("gdi32.dll")]
public static extern bool DeleteObject(IntPtr hObject);
```
#### 参数
参数名|类型|描述
---|--|--
hObject|IntPtr|对象指针

#### 返回值
bool
操作是否成功

### GetQrCodeImageSource
#### 原型
```C#
public static ImageSource GetQrCodeImageSource(Bitmap qrCodeImage)
```
#### 参数
参数名|类型|描述
---|--|--
qrCodeImage|System.Drawing.Bitmap|二维码图片

#### 返回值
System.Windows.Media.ImageSource
二维码图片ImageSource实例

#### 注意
`.net standard`和`.net core`下无此方法

### LoginByQrCode
#### 原型
```C#
public static Bitmap LoginByQrCode()
```

#### 返回值
System.Drawing.Bitmap
二维码图片

## 内部方法
### RaiseQrCodeRefresh
#### 原型
```C#
internal static void RaiseQrCodeRefresh(Bitmap newQrCode)
```
#### 参数
参数名|类型|描述
---|--|--
newQrCode|System.Drawing.Bitmap|新二维码

#### 注意
该方法不可从程序集外访问

### RaiseQrCodeStatus_Changed
#### 原型
```C#
internal static void RaiseQrCodeStatus_Changed(QrCodeStatus status, Account account = null)
```
#### 参数
参数名|类型|描述
---|--|--
status|[QrCodeStatus](#QrCodeStatus)|二维码状态
account|[Account](/LeoChen98/BiliAccount/wiki/BiliAccount#Account)|登录成功时有值，账号信息实例

#### 注意
该方法不可从程序集外访问