---
title: "BarsSinceLastEntry-获得当前持仓的最后一个建仓位置到当前位置的Bar计数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=875"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "875"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# BarsSinceLastEntry-获得当前持仓的最后一个建仓位置到当前位置的Bar计数

### BarsSinceLastEntry-获得当前持仓的最后一个建仓位置到当前位置的Bar计数 

```cpp
Integer BarsSinceLastEntry()
```

**说明：**

> 获得当前持仓的最后一个建仓位置到当前位置的Bar计数。<br>
> 只有当MarketPosition != 0时，即有持仓的状况下，该函数才有意义，否则返回0。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 当前持仓的最后一个建仓位置到当前位置的Bar计数 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("BarsSinceLastEntry:" + Text(BarsSinceLastEntry()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
