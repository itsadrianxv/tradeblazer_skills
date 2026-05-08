---
title: "OpenIntD-求N天前的持仓量"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=840"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "840"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# OpenIntD-求N天前的持仓量

### OpenIntD-求N天前的持仓量 

```cpp
Numeric OpenIntD(Numeric daysAgo)
```

**说明：**

> 求N天前的持仓量。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| daysAgo | Numeric | 最近N天，0为当天，1为昨天，依次类推 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | N天前的持仓量 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("OpenIntD:" + Text(OpenIntD(3)));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar数据 ]&type=search" target=_blank>[ 案例：bar数据 ]</a>
