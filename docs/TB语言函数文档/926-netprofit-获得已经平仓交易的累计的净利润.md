---
title: "NetProfit-获得已经平仓交易的累计的净利润"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=926"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "926"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# NetProfit-获得已经平仓交易的累计的净利润

### NetProfit-获得已经平仓交易的累计的净利润 

```cpp
Numeric NetProfit()
```

**说明：**

> 获得已经平仓交易的累计的净利润，已考虑交易费用。<br>
> NetProfit = GrossProfit + GrossLoss

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 已经平仓交易的累计的净利润 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("NetProfit:" + Text(NetProfit()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
