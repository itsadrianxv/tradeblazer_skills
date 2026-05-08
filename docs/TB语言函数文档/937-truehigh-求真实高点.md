---
title: "TrueHigh-求真实高点"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=937"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "937"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# TrueHigh-求真实高点

### TrueHigh-求真实高点 

```cpp
Numeric TrueHigh()
```

**说明：**

> 该函数计算当前周期的最高价和昨收盘价的较高值。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 真实高点 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("TrueHigh:" + Text(TrueHigh()));
    }
```
