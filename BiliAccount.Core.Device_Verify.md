## 私有属性
属性名|类型|描述
---|--|--
TimeStamp|long|Unix时间戳

## 公开方法
方法名|返回类型|描述
---|--|--
[GetAccount](#GetAccount)|void|获取登录账号信息
[SMS_Send](#SMS_Send)|void|发送验证码信息
[Verify](#Verify)|string|验证设备

## 私有方法
方法名|返回类型|描述
---|--|--
[GetMD5](#GetMD5)|string|获取字符串md5
[GetSign](#GetSign)|string|获取参数签名

## 公有类
类名|描述
--|--
GetAccount_Exception|获取登录账号信息错误
Verify_Exception|设备验证错误

## 私有类
类名|描述
--|--
GetAccount_DataTemplete|登录数据模板
Verify_DataTemplete|设备验证返回值数据模板

***

## 公开方法
### GetAccount
#### 原型
```C#
public static void GetAccount(string code, ref Account account)
```
#### 参数
参数名|类型|描述
---|--|--
code|string|验证设备返回的code
`ref` account|[Account](/LeoChen98/BiliAccount/wiki/BiliAccount#Account)|账号信息实例

#### 错误
类名|描述
--|--
GetAccount_Exception|获取登录账号信息错误

### SMS_Send
#### 原型
```C#
public static void SMS_Send(string challenge, string key, string tmp_token, string validate)
```

#### 参数
参数名|类型|描述
---|--|--
challenge|string|challenge
key|string|captcha_key
tmp_token|string|tmp_token
validate|string|validate

#### 错误
类名|描述
--|--
Exceptions.SMS_Send_Exception|信息发送错误


### Verify
#### 原型
```C#
public static string Verify(string code, string tmp_token)
```

#### 参数
参数名|类型|描述
---|--|--
code|string|短信验证码
tmp_token|string|tmp_token

#### 错误
类名|描述
--|--
Verify_Exception|设备验证错误

#### 返回值
string
验证设备code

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
