---
title: "TotalBarsEvenTrades-获得保本交易的总持仓Bar数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=909"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "909"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# TotalBarsEvenTrades-获得保本交易的总持仓Bar数

### TotalBarsEvenTrades-获得保本交易的总持仓Bar数 

```cpp
Integer TotalBarsEvenTrades()
```

**说明：**

> 获得保本交易的总持仓Bar数，已考虑交易费用。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 保本交易的总持仓Bar数 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("TotalBarsEvenTrades:" + Text(TotalBarsEvenTrades()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
