---
title: "MaxEntries-获得最大的建仓次数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=883"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "883"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# MaxEntries-获得最大的建仓次数

### MaxEntries-获得最大的建仓次数 

```cpp
Integer MaxEntries()
```

**说明：**

> 获得最大的建仓次数。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 最大的建仓次数 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("MaxEntries:" + Text(MaxEntries()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
