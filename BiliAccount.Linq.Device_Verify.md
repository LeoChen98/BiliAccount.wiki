## 公开方法
方法名|返回类型|描述
---|--|--
[GetAccount](#GetAccount)|void|获取登录账号信息
[SMS_Send](#SMS_Send)|void|发送验证码信息
[Verify](#Verify)|string|验证设备(+1重载)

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
[Exceptions.GetAccount_Exception](/LeoChen98/BiliAccount/wiki/BiliAccount.Exceptions)|获取登录账号信息错误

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
[Exceptions.SMS_Send_Exception](/LeoChen98/BiliAccount/wiki/BiliAccount.Exceptions)|信息发送错误


### Verify
#### Verify(string,string)
##### 原型
```C#
public static string Verify(string code, string tmp_token)
```

##### 参数
参数名|类型|描述
---|--|--
code|string|短信验证码
tmp_token|string|tmp_token

##### 错误
类名|描述
--|--
[Exceptions.Verify_Exception](/LeoChen98/BiliAccount/wiki/BiliAccount.Exceptions)|设备验证错误

##### 返回值
string
验证设备code

#### Verify(string,string,ref Account)
##### 描述
返回账号信息的设备验证

##### 原型
```C#
public static void Verify(string code, string tmp_token, ref Account account)
```

##### 参数
参数名|类型|描述
---|--|--
code|string|短信验证码
tmp_token|string|tmp_token
`ref` Account|[Account](/LeoChen98/BiliAccount/wiki/BiliAccount#Account)|账号实例

##### 错误
类名|描述
--|--
[Exceptions.Verify_Exception](/LeoChen98/BiliAccount/wiki/BiliAccount.Exceptions)|设备验证错误