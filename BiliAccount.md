## 工程结构
命名空间|描述
----|--
[BiliAccount](#BiliAccount)|包含账号信息模板和公共功能实现
[BiliAccount.Core](/LeoChen98/BiliAccount/wiki/BiliAccount.Core)|核心功能实现
[BiliAccount.Linq](/LeoChen98/BiliAccount/wiki/BiliAccount.Linq)|外部调用接口

## BiliAccount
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
      <td><a herf="#Account">Account</a></td>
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
      <td rowspan="8"><strong>基于QRCoder 1.3.5的本地化实现</strong><br/>.net standard 2.0下直接调用QRCoder 1.3.6的dll，不携带该类。</td>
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
