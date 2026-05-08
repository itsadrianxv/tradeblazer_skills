---
title: "IsMarkSymbol-判断合约是否选中"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1016"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1016"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# IsMarkSymbol-判断合约是否选中

### IsMarkSymbol-判断合约是否选中 

```cpp
Bool IsMarkSymbol()
```

**说明：**

> 判断合约是否选中。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 选中返回True，否则返回False |

**示例：**

```cpp
Events
    OnReady()
    {
        Print("IsMarkSymbol:" + IIFString(IsMarkSymbol, "True", "False"));
        MarkSymbol();
        Print("IsMarkSymbol:" + IIFString(IsMarkSymbol, "True", "False"));
    }
```
