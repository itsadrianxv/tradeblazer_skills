---
title: "BarsSinceToday-求当天的第一个数据到当前的Bar数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=821"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "821"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# BarsSinceToday-求当天的第一个数据到当前的Bar数

### BarsSinceToday-求当天的第一个数据到当前的Bar数 

```cpp
Numeric BarsSinceToday()
```

**说明：**

> 求当天的第一个数据到当前的Bar数。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 当天的第一个数据到当前的Bar数 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("BarsSinceToday:" + Text(BarsSinceToday()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar时间 ]&type=search" target=_blank>[ 案例：bar时间 ]</a>
