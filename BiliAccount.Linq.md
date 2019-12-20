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
IsTokenAvailable|bool|检查token可用性
LoginByPassword|[Account](/LeoChen98/BiliAccount/wiki/BiliAccount#Account)|用账号密码登录
LoginByPasswordWithCaptcha|void|带验证码的账号密码登录
RefreshToken|System.DateTime?|token续期
SSO|object[]|SSO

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
# ByQrCode