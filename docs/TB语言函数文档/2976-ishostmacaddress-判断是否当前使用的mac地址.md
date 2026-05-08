---
title: "IsHostMacAddress-判断是否当前使用的Mac地址"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=2976"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "2976"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# IsHostMacAddress-判断是否当前使用的Mac地址

### 44.15 IsHostMacAddress-判断是否当前使用的Mac地址

```
Bool IsHostMacAddress(String macAddress /* 本机MAC地址 */)
```

**变更记录：**

| 版本 | 版本号 | 操作 | 说明 |
| ---- | ---- | ---- | ---- |
| TBLeader|v1.3.55 | 添加 ||
| TBQuant3|v3.2.35 | 添加 ||

**说明：**

> 判断指定的mac地址是否时当前软件使用的本地mac地址

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| macAddress  | String |本地mac地址|

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool |True:当前使用的mac地址，False:非当前使用的mac地址|

**示例：**

```
Events
    OnInit()
    {
        print("IsHostMacAddress = "+IIFString(IsHostMacAddress("127.0.0.1"),"True","False"));
    }
```
