---
title: "GetVersion-获取当前登录软件产品版本信息\版本号"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=3129"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "3129"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetVersion-获取当前登录软件产品版本信息\版本号

### 29.134 GetVersion-获取当前登录软件产品版本信息\版本号

```cpp
String GetVersion()
```

**变更记录：**

| 版本 | 版本号 | 操作 | 说明 |
| ---- | ---- | ---- | ---- |
| TBQuant|v1.4.4.5 | 添加 ||
| TBLeader|v1.3.63.8 | 添加 ||
| TBQuant3|v3.2.40 | 添加 ||

**说明：**

> 返回当前登录软件产品版本信息

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 当前登录软件产品版本信息 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("GetVersion:" + GetVersion());
    }
```
