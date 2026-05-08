---
title: "Low-当前策略应用商品在当前Bar的最低价"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=828"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "828"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Low-当前策略应用商品在当前Bar的最低价

### Low-当前策略应用商品在当前Bar的最低价 

```cpp
Numeric Low()
```

**说明：**

> 当前策略应用商品在当前Bar的最低价，Tick时为当时的委买价，支持bar回溯。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 当前Bar的最低价 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("Low:" + Text(Low()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar数据 ]&type=search" target=_blank>[ 案例：bar数据 ]</a>
