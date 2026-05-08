---
title: "TrueLow-求真实低点"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=938"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "938"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# TrueLow-求真实低点

### TrueLow-求真实低点 

```cpp
Numeric TrueLow()
```

**说明：**

> 该函数计算当前周期的最低值和昨收盘价的较低值。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 真实低点 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("TrueLow:" + Text(TrueLow()));
    }
```
