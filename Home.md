# 解决方案结构
项目名|备注
--|--
[BiliAccount](/LeoChen98/BiliAccount/wiki/BiliAccount)|BiliAccount类库
[BiliAccount.TestProject](/LeoChen98/BiliAccount/wiki/BiliAccount.TestProject)|测试工程

## 支持与依赖
框架|版本|依赖
---|---|---
.net framework|≥3.5|（无）
.net standard|≥2.0|Newtonsoft.Json (≥ 12.0.3)<br/>QRCoder (≥ 1.3.6)<br/>System.Drawing.Common (≥ 4.7.0)
.net core|≥3.0|Newtonsoft.Json (≥ 12.0.3)<br/>QRCoder (≥ 1.3.6)<br/>System.Drawing.Common (≥ 4.7.0)

# 获取与使用

[![Nuget (with prereleases)](https://img.shields.io/nuget/vpre/BiliAccount?color=%23004080&logo=nuget)](https://www.nuget.org/packages/BiliAccount/)
[![GitHub release (latest by date including pre-releases)](https://img.shields.io/github/v/release/LeoChen98/BiliAccount?include_prereleases&logo=github)](https://github.com/LeoChen98/BiliAccount/releases/latest)

**在使用以下命令时请将`Version`节点改为上述最新版本，否则可能会有错误。**

工具|命令/代码
--|--
Package Manager|`Install-Package BiliAccount -Version 2.0.3.10`
.NET CLI|`dotnet add package BiliAccount --version 2.0.3.10`
PackageReference|`<PackageReference Include="BiliAccount" Version="2.0.3.10" />`
Packet CLI|`paket add BiliAccount --version 2.0.3.10`

# 测试
## 方案1
将解决方案启动项目设置为`BiliAccount.TestProject`，正常调试。
## 方案2
1. 生成解决方案，将`BiliAccount`项目的调试设置为`可执行文件`
2. 将启动路径设置到`$(SolutionDir)BiliAccount.TestProject\bin\Debug\BiliAccount.TestProject.exe`
3. 将生成的`net45\BiliAccount.dll`复制到`$(SolutionDir)BiliAccount.TestProject\bin\Debug\`
4. 将解决方案启动项目设置为`BiliAccount`，正常调试。