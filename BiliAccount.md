## 工程结构
命名空间|描述
----|--
[BiliAccount](#BiliAccount)|包含账号信息模板和公共功能实现
[BiliAccount.Core](/LeoChen98/BiliAccount/wiki/BiliAccount.Core)|核心功能实现
[BiliAccount.Linq](/LeoChen98/BiliAccount/wiki/BiliAccount.Linq)|外部调用接口
[BiliAccount.Exceptions](/LeoChen98/BiliAccount/wiki/BiliAccount.Exceptions)|公用错误命名空间

## BiliAccount
### 命名空间结构
<table>
  <thead>
    <td>文件</td>
    <td>类名</td>
    <td>关键字</td>
    <td>描述</td>
  </thead>
  <tbody>
    <tr>
      <td>Account.cs</td>
      <td><a href="#Account">Account</a></td>
      <td>public</td>
      <td>账号信息模板</td>
    </tr>
    <tr>
      <td>Http.cs</td>
      <td>Http</td>
      <td>internal</td>
      <td>Http请求实现</td>
    </tr>
    <tr>
      <td>RSA.cs</td>
      <td>RSA</td>
      <td>internal</td>
      <td>RSA加解密实现</td>
    </tr>
    <tr>
      <td>Framework4.0Methods\Stream4Methods.cs</td>
      <td>Stream4Methods</td>
      <td>internal</td>
      <td rowspan="7"><strong>基于QRCoder 1.3.5的本地化实现</strong><br/>.net standard 2.0下直接调用QRCoder 1.3.6的dll，不携带该类。</td>
    </tr>
    <tr>
      <td>Framework4.0Methods\String4Methods.cs</td>
      <td>String4Methods</td>
      <td>internal</td>
    </tr>
    <tr>
      <td>QRCode\AbstractQRCode.cs</td>
      <td>AbstractQRCode</td>
      <td>internal</td>
    </tr>
    <tr>
      <td>QRCode\PayloadGenerator.cs</td>
      <td>PayloadGenerator</td>
      <td>internal</td>
    </tr>
    <tr>
      <td>QRCode\QRCode.cs</td>
      <td>QRCode</td>
      <td>internal</td>
    </tr>
    <tr>
      <td>QRCode\QRCodeData.cs</td>
      <td>QRCodeData</td>
      <td>internal</td>
    </tr>
    <tr>
      <td>QRCode\QRCodeGenerator.cs</td>
      <td>QRCodeGenerator</td>
      <td>internal</td>
    </tr>
  </tbody>
</table>

### Account
成员|类型|描述
--|--|--
AccessToken|string|AccessToken
CaptchaPic|Bitmap|验证码图片
Cookies|CookieCollection|Cookies集合
CsrfToken|string|csrf值
EncryptedPassword|string|加密后的密码
Expires_AccessToken|DateTime|AccessToken的过期时间
Expires_Cookies|DateTime|Cookies的过期时间
LoginStatus|LoginStatusEnum|登录状态
Password|string|密码
RefreshToken|string|RefreshToken
strCookies|string|Cookies字符串
Tel|string|短信验证的手机号
Uid|string|登录uid
Url|string|短信验证的url
UserName|string|账号登录名
[LoginStatusEnum](#LoginStatusEnum)|enum|登录状态枚举

#### LoginStatusEnum
枚举名|值|描述
---|-|--
NeedSafeVerify|-4|设备安全验证
NeedTelVerify|-3|手机验证
NeedCaptcha|-2|图片验证码
WrongPassword|-1|密码错误
None|0|未登录
ByQrCode|1|二维码登录成功
ByPassword|2|账号密码登录成功
BySMS|3|短信登录成功