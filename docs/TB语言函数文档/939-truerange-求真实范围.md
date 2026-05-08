---
title: "TrueRange-求真实范围"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=939"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "939"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# TrueRange-求真实范围

### TrueRange-求真实范围 

```cpp
Numeric TrueRange()
```

**说明：**

> 该函数计算当前周期的真实高点和真实低点的差值。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 真实范围 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("TrueRange:" + Text(TrueRange()));
    }
```
