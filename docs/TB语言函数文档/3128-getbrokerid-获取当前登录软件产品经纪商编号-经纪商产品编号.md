---
title: "GetBrokerID-获取当前登录软件产品经纪商编号\经纪商产品编号"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=3128"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "3128"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetBrokerID-获取当前登录软件产品经纪商编号\经纪商产品编号

### 29.13 GetBrokerID-获取当前登录软件产品经纪商编号\经纪商产品编号

```cpp
String GetBrokerID()
```

**变更记录：**

| 版本 | 版本号 | 操作 | 说明 |
| ---- | ---- | ---- | ---- |
| TBQuant|v1.4.4.5 | 添加 ||
| TBLeader|v1.3.63.8 | 添加 ||
| TBQuant3|v3.2.40 | 添加 ||

**说明：**

> 返回当前登录软件产品经纪商编号，为空为通用版本

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 当前登录软件产品经纪商编号 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("GetBrokerID:" + GetBrokerID());
    }
```
