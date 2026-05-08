---
title: "CurrentEntries-获得当前持仓的建仓次数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=881"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "881"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# CurrentEntries-获得当前持仓的建仓次数

### CurrentEntries-获得当前持仓的建仓次数 

```cpp
Integer CurrentEntries()
```

**说明：**

> 获得当前持仓的建仓次数。<br>
> 只有当MarketPosition != 0时，即有持仓的状况下，该函数才有意义，否则返回0。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 当前持仓的建仓次数 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("CurrentEntries:" + Text(CurrentEntries()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
