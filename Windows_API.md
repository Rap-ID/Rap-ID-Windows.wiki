WiAuth WindowsAPI文档
=====

起草：小傅Fox

复核：

终审：

版本：0.3-draft

请求方式
-----

1. URL Protocol

URL Protocol
-----

### 定义

本程序向系统注册了`rapid://`的URL Protocol。

### 请求流程

1. 链接到URL Protocol页面
2. Rap-ID进行授权
3. Rap-ID打开指定回调的页面

### URL

页面的URL应当形如：

```
rapid://authorize/?callback=CALLBACK
```

#### 说明

`CALLBACK`为回调页面的URL经过URL Encode的结果。

执行回调时Rap-ID会将`token`附加在`CALLBACK`后。如果授权出现问题，回复的token将为`ERROR`

#### 示例

打开的URL应当形如：

```
rapid://authorize/?callback=http%3a%2f%2fcotr.me%2fcallback.html%3ftoken%3d
```

而WiAuth打开的回调页为：

```
http://cotr.me/callback.html?token=aj5b1s02eokusotu0ej0l9c5m1
```