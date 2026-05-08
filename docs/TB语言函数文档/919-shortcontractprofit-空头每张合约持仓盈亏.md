---
title: "shortContractProfit-空头每张合约持仓盈亏"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=919"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "919"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# shortContractProfit-空头每张合约持仓盈亏

### shortContractProfit-空头每张合约持仓盈亏 

```cpp
Numeric shortContractProfit()
```

**说明：**

> 空头每张合约持仓盈亏。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 空头每张合约持仓盈亏 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("shortContractProfit:" + Text(shortContractProfit()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
