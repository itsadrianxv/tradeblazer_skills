---
title: "shortEntryTime-空头持仓的第一次建仓时间"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=860"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "860"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# shortEntryTime-空头持仓的第一次建仓时间

### shortEntryTime-空头持仓的第一次建仓时间 

```cpp
TimeStamp shortEntryTime()
```

**说明：**

> 空头持仓的第一次建仓时间。<br>
> v1.3.3.0版本修改。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| TimeStamp | 空头持仓的第一次建仓<a href="/helper?product_id=999&search=时间&type=search" target=_blank>时间</a> |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("shortEntryTime:" + Text(shortEntryTime()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar策略指标 ]&type=search" target=_blank>[ 案例：bar策略指标 ]</a>
