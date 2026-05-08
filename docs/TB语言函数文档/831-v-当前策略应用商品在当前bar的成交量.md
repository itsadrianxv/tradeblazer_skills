---
title: "V-当前策略应用商品在当前Bar的成交量"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=831"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "831"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# V-当前策略应用商品在当前Bar的成交量

### V-当前策略应用商品在当前Bar的成交量 

```cpp
Numeric V()
```

**说明：**

> 当前策略应用商品在当前Bar的成交量，Vol的简写，支持bar回溯。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 当前Bar的成交量 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("V:" + Text(V()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar数据 ]&type=search" target=_blank>[ 案例：bar数据 ]</a>
