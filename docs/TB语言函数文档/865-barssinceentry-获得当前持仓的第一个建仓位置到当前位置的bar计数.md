---
title: "BarsSinceEntry-获得当前持仓的第一个建仓位置到当前位置的Bar计数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=865"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "865"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# BarsSinceEntry-获得当前持仓的第一个建仓位置到当前位置的Bar计数

### BarsSinceEntry-获得当前持仓的第一个建仓位置到当前位置的Bar计数 

```cpp
Integer BarsSinceEntry()
```

**说明：**

> 获得当前持仓的第一个建仓位置到当前位置的Bar计数。<br>
> 只有当MarketPosition != 0时，即有持仓的状况下，该函数才有意义，否则返回0。<br>
> 注意：在开仓Bar上为0。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 当前持仓的第一个建仓位置到当前位置的Bar计数 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("BarsSinceEntry:" + Text(BarsSinceEntry()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
