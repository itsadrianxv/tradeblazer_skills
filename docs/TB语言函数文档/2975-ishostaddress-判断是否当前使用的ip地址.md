---
title: "IsHostAddress-判断是否当前使用的IP地址"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=2975"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "2975"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# IsHostAddress-判断是否当前使用的IP地址

### 44.14 IsHostAddress-判断是否当前使用的IP地址

```
Bool IsHostAddress(String ip /* 本机IP地址 */)
```

**变更记录：**

| 版本 | 版本号 | 操作 | 说明 |
| ---- | ---- | ---- | ---- |
| TBLeader|v1.3.55 | 添加 ||
| TBQuant3|v3.2.35 | 添加 ||

**说明：**

> 判断指定的ip是否时当前软件使用的本地Ip地址

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| ip  | String |本地ip地址|

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool |True:当前使用的iP地址，False:非当前使用的ip地址|

**示例：**

```
Events
    OnInit()
    {
        print("IsHostAddress = "+IIFString(IsHostAddress("127.0.0.1"),"True","False"));
    }
```
