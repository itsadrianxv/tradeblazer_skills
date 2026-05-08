---
title: "DayBarsNumI-一个交易日包含多少根BAR的函数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=822"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "822"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# DayBarsNumI-一个交易日包含多少根BAR的函数

### DayBarsNumI-一个交易日包含多少根BAR的函数 

```cpp
Numeric DayBarsNumI(Numeric i, Numeric daysago)
```

**说明：**

> 一个交易日包含多少根BAR的函数。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| i       | Numeric | 第i个数据源 |
| daysago | Numeric | 回溯daysago个交易日 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 一个交易日包含多少根BAR的数值 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Integer i;
        For i = 0 To DataCount - 1
        {
            data[i].Print(Symbol + ",DayBarsNumI:" + Text(DayBarsNumI(i, 3)));
        }
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar时间 ]&type=search" target=_blank>[ 案例：bar时间 ]</a>
