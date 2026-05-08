---
title: "OpenInt-当前策略应用商品在当前Bar的持仓量"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=833"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "833"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# OpenInt-当前策略应用商品在当前Bar的持仓量

### OpenInt-当前策略应用商品在当前Bar的持仓量 

```cpp
Numeric OpenInt()
```

**说明：**

> 当前策略应用商品在当前Bar的持仓量，支持bar回溯。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 当前Bar的持仓量 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("OpenInt:" + Text(OpenInt()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar数据 ]&type=search" target=_blank>[ 案例：bar数据 ]</a>
