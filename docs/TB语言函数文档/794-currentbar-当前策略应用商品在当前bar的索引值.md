---
title: "CurrentBar-当前策略应用商品在当前Bar的索引值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=794"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "794"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# CurrentBar-当前策略应用商品在当前Bar的索引值

### CurrentBar-当前策略应用商品在当前Bar的索引值 

```cpp
Integer CurrentBar()
```

**说明：**

> 当前策略应用商品当前Bar的索引值，第一个Bar返回值为0，以下其他Bar递增。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 当前Bar的索引值，第一个Bar返回值为0，以下其他Bar递增 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("CurrentBar:" + Text(CurrentBar()));
    }
```
