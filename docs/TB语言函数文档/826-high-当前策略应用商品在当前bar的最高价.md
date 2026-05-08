---
title: "High-当前策略应用商品在当前Bar的最高价"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=826"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "826"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# High-当前策略应用商品在当前Bar的最高价

### High-当前策略应用商品在当前Bar的最高价 

```cpp
Numeric High()
```

**说明：**

> 当前策略应用商品在当前Bar的最高价，Tick时为当时的委卖价，支持bar回溯。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 当前Bar的最高价 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("High:" + Text(High()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar数据 ]&type=search" target=_blank>[ 案例：bar数据 ]</a>
