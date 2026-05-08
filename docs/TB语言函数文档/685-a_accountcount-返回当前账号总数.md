---
title: "A_AccountCount-返回当前账号总数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=685"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "685"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_AccountCount-返回当前账号总数

### A_AccountCount-返回当前账号总数

```cpp
Integer A_AccountCount()
```

**说明：**

> 返回当前账号总数。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 当前账号总数 |

**示例：**

```cpp
Events
    OnReady()
    {
        Integer count = A_AccountCount();//返回当前账号总数
        Print("A_AccountCount:" + Text(count));
    }
```
