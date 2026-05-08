---
title: "PercentProfit-获得盈利的成功率"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=928"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "928"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# PercentProfit-获得盈利的成功率

### PercentProfit-获得盈利的成功率 

```cpp
Numeric PercentProfit()
```

**说明：**

> 获得盈利的成功率，已考虑交易费用。<br>
> PercentProfit = (NumWinTrades / TotalTrades) *100% 

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 盈利的成功率 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("PercentProfit:" + Text(PercentProfit()));
    }
```
<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
