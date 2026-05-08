---
title: "CloseD-求N天前的收盘价"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=839"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "839"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# CloseD-求N天前的收盘价

### CloseD-求N天前的收盘价

```cpp
Numeric CloseD(Numeric daysAgo)
```

**说明：**

> 求N天前的收盘价。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| daysAgo | Numeric | 最近N天，0为当天，1为昨天，依次类推 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | N天前的收盘价 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("CloseD:" + Text(CloseD(3)));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar数据 ]&type=search" target=_blank>[ 案例：bar数据 ]</a>
