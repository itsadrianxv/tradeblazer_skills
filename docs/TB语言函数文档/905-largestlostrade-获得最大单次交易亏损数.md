---
title: "LargestLosTrade-获得最大单次交易亏损数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=905"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "905"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# LargestLosTrade-获得最大单次交易亏损数

### LargestLosTrade-获得最大单次交易亏损数 

```cpp
Integer LargestLosTrade()
```

**说明：**

> 获得最大单次交易亏损数，已考虑交易费用。<br>
> 注：该值为负数。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 最大单次交易亏损数 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("LargestLosTrade:" + Text(LargestLosTrade()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
