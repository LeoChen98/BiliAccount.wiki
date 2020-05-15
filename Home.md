# 解决方案结构
项目名|备注
--|--
[BiliAccount](//github.com/LeoChen98/BiliAccount/wiki/BiliAccount)|BiliAccount类库
[BiliAccount.Geetest](//github.com/LeoChen98/BiliAccount.Geetest/wiki)|用于处理B站账号操作过程中的极验验证码的类库
[BiliAccount.Geetest.Controls](//github.com/LeoChen98/BiliAccount.Geetest.Controls/wiki)|用于处理B站账号操作过程中的极验验证码的控件和窗体类库
[BiliAccount.TestProject](//github.com/LeoChen98/BiliAccount/wiki/BiliAccount.TestProject)|测试工程
[BiliAccount.TestProject.Winforms](//github.com/LeoChen98/BiliAccount.Geetest.Controls/wiki/BiliAccount.TestProject.Winforms)|Winform测试工程
[BiliAccount.TestProject.WPF](//github.com/LeoChen98/BiliAccount.Geetest.Controls/wiki/BiliAccount.TestProject.WPF)|WPF测试工程
[BiliAccount.Core31TestProject](//github.com/LeoChen98/BiliAccount/wiki/BiliAccount.Core31TestProject)|Core3.1命令行测试工程

## 支持与依赖
框架|版本|依赖|备注
---|---|---|---
.net framework|≥3.5|（无）|`2.0.0.7`前只支持`.net framework 4.5`
.net standard|≥2.0|[Newtonsoft.Json](//github.com/JamesNK/Newtonsoft.Json) (≥ 12.0.3)<br/>[QRCoder](//github.com/codebude/QRCoder/) (≥ 1.3.6)<br/>[System.Drawing.Common](//github.com/dotnet/corefx) (≥ 4.7.0)|`2.0.0.7`起支持
.net core|≥3.0|[Newtonsoft.Json](//github.com/JamesNK/Newtonsoft.Json) (≥ 12.0.3)<br/>[QRCoder](//github.com/codebude/QRCoder/) (≥ 1.3.6)<br/>[System.Drawing.Common](//github.com/dotnet/corefx) (≥ 4.7.0)|`2.0.2.9`起支持

# 获取与使用

[![Nuget (with prereleases)](https://img.shields.io/nuget/vpre/BiliAccount?color=%23004080&logo=nuget)](https://www.nuget.org/packages/BiliAccount/)
[![GitHub release (latest by date including pre-releases)](https://img.shields.io/github/v/release/LeoChen98/BiliAccount?include_prereleases&logo=github)](https://github.com/LeoChen98/BiliAccount/releases/latest)

**在使用以下命令时请将`Version`节点改为上述最新版本，否则可能会有错误。**

工具|命令/代码
--|--
Package Manager|`Install-Package BiliAccount -Version 2.2.0.12`
.NET CLI|`dotnet add package BiliAccount --version 2.2.0.12`
PackageReference|`<PackageReference Include="BiliAccount" Version="2.2.0.12" />`
Packet CLI|`paket add BiliAccount --version 2.2.0.12`

# 后端配置
本类库默认不需要进行后端配置，`zhangbudademao.com`将提供后端服务并将资源维护在最新版本。但如有需要，可将`Init.json`中值修改完毕后上传到自己的服务器，并将[`Core\Config.cs`](/LeoChen98/BiliAccount/wiki/BiliAccount.Core.Config)中[`init_url`](/LeoChen98/BiliAccount/wiki/BiliAccount.Core.Config#私有常量)的请求地址改为自己的地址。
## 示例
```C#
        /// <summary>
        /// 后端配置文件地址（如非必要请勿修改）
        /// </summary>
        private const string init_url ="http://abc.example.com/Init.json";
```

# 测试
## 方案1
将解决方案启动项目设置为`BiliAccount.TestProject`，正常调试。
## 方案2
1. 生成解决方案，将`BiliAccount`项目的调试设置为`可执行文件`
2. 将启动路径设置到`$(SolutionDir)BiliAccount.TestProject\bin\Debug\BiliAccount.TestProject.exe`
3. 将生成的`net45\BiliAccount.dll`复制到`$(SolutionDir)BiliAccount.TestProject\bin\Debug\`
4. 将解决方案启动项目设置为`BiliAccount`，正常调试。