---
title: "GetUserID-获取当前登录软件账户\软件账号\软件用户\软件ID"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1023"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1023"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetUserID-获取当前登录软件账户\软件账号\软件用户\软件ID

### 29.3 GetUserID-获取当前登录软件账户\软件账号\软件用户\软件ID

```cpp
String GetUserID()
```

**说明：**

> 返回当前登录的软件用户名ID。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 当前登录的用户ID |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("GetUserID:" + GetUserID());
    }
```
