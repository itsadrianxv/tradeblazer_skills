---
title: "QuoteStatus-返回当前策略应用的行情状态值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=802"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "802"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# QuoteStatus-返回当前策略应用的行情状态值

### QuoteStatus-返回当前策略应用的行情状态值 

```cpp
Integer QuoteStatus()
```

**说明：**

> 返回当前策略应用的行情状态值。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | <a href="/helper?product_id=999&search=行情状态值&type=search" target=_blank>行情状态值</a>，如：Enum_QuoteStatus_RealTime、Enum_QuoteStatus_History |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("QuoteStatus:" + Text(QuoteStatus()));
    }
```
