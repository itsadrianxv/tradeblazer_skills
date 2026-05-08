---
title: "IsTradeEnabled-是否开启了自动交易"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1027"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1027"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# IsTradeEnabled-是否开启了自动交易

### IsTradeEnabled-是否开启了自动交易 

```cpp
Bool IsTradeEnabled()
```

**说明：**

> 是否开启了自动交易。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 开启了自动交易返回True，否则返回False |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Bool ret = IsTradeEnabled();
        Print("IsTradeEnabled:" + IIFString(ret, "True", "False"));
    }
```
