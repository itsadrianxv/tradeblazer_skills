---
title: "Portfolio_UsedMargin-获得当前的持仓保证金"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=853"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "853"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Portfolio_UsedMargin-获得当前的持仓保证金

### Portfolio_UsedMargin-获得当前的持仓保证金 

```cpp
Numeric Portfolio_UsedMargin()
```

**说明：**

> 获得当前的持仓保证金。
> 按开盘价结算

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 当前的持仓保证金 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("Portfolio_UsedMargin:" + Text(Portfolio_UsedMargin()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
