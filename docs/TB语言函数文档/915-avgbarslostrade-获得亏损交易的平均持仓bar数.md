---
title: "AvgBarsLosTrade-获得亏损交易的平均持仓Bar数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=915"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "915"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# AvgBarsLosTrade-获得亏损交易的平均持仓Bar数

### AvgBarsLosTrade-获得亏损交易的平均持仓Bar数 

```cpp
Integer AvgBarsLosTrade()
```

**说明：**

> 获得亏损交易的平均持仓Bar数。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 亏损交易的平均持仓Bar数 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("AvgBarsLosTrade:" + Text(AvgBarsLosTrade()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
