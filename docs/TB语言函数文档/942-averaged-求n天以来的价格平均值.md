---
title: "AverageD-求N天以来的价格平均值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=942"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "942"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# AverageD-求N天以来的价格平均值

### AverageD-求N天以来的价格平均值 

```cpp
Numeric AverageD(Numeric DataType,Numeric Length)
```

**说明：**

> 该函数计算N天以来的价格平均值。<br>
> 当序列值的CurrentBar小于Length时，该函数返回无效值。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| DataType | Numeric | 用于求平均的类型，1 - 收盘价，2 - 开盘价，3 - 最高价，4 - 最低价，5 - 成交量，6 - 持仓量 |
| Length   | Numeric | 需要计算的周期数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | N天以来的价格平均值 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("AverageD:" + Text(AverageD(1, 10)));
    }
```
