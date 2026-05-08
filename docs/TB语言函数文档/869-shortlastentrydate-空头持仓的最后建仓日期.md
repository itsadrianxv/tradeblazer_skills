---
title: "shortLastEntryDate-空头持仓的最后建仓日期"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=869"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "869"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# shortLastEntryDate-空头持仓的最后建仓日期

### shortLastEntryDate-空头持仓的最后建仓日期 

```cpp
TimeStamp shortLastEntryDate()
```

**说明：**

> 空头持仓的最后建仓日期。<br>
> v1.3.3.0版本修改。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| TimeStamp | 空头持仓的最后建仓<a href="/helper?product_id=999&search=日期&type=search" target=_blank>日期</a> |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("shortLastEntryDate:" + Text(shortLastEntryDate()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
