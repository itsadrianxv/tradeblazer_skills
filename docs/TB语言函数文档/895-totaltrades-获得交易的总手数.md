---
title: "TotalTrades-获得交易的总手数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=895"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "895"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# TotalTrades-获得交易的总手数

### TotalTrades-获得交易的总手数 

```cpp
Integer TotalTrades()
```

**说明：**

> 获得交易的总手数。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 交易的总手数 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("TotalTrades:" + Text(TotalTrades()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
