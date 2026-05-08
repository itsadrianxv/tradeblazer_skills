---
title: "GrossLoss-获得累计的总亏损"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=917"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "917"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GrossLoss-获得累计的总亏损

### GrossLoss-获得累计的总亏损 

```cpp
Numeric GrossLoss()
```

**说明：**

> 获得累计的总亏损，已考虑交易费用。<br>
> 注：该值为负数。 

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 累计的总亏损 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("GrossLoss:" + Text(GrossLoss()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
