---
title: "shortEntries-空头建仓次数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=880"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "880"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# shortEntries-空头建仓次数

### shortEntries-空头建仓次数 

```cpp
Integer shortEntries()
```

**说明：**

> 空头建仓次数。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 空头建仓次数 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("shortEntries:" + Text(shortEntries()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
