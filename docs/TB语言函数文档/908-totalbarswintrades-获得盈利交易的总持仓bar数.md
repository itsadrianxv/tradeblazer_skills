---
title: "TotalBarsWinTrades-获得盈利交易的总持仓Bar数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=908"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "908"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# TotalBarsWinTrades-获得盈利交易的总持仓Bar数

### TotalBarsWinTrades-获得盈利交易的总持仓Bar数 

```cpp
Integer TotalBarsWinTrades()
```

**说明：**

> 获得盈利交易的总持仓Bar数，已考虑交易费用。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 盈利交易的总持仓Bar数 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("TotalBarsWinTrades:" + Text(TotalBarsWinTrades()));
    }
```
<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
