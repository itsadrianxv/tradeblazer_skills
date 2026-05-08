---
title: "ContractProfit-获得当前持仓位置的每手浮动盈亏"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=920"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "920"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ContractProfit-获得当前持仓位置的每手浮动盈亏

### ContractProfit-获得当前持仓位置的每手浮动盈亏 

```cpp
Numeric ContractProfit()
```

**说明：**

> 获得当前持仓位置的每手浮动盈亏。<br>
> 只有当MarketPosition != 0时，即有持仓的状况下，该函数才有意义，否则返回0。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 当前持仓位置的每手浮动盈亏 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("ContractProfit:" + Text(ContractProfit()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
