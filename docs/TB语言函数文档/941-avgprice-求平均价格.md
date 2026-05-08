---
title: "AvgPrice-求平均价格"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=941"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "941"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# AvgPrice-求平均价格

### AvgPrice-求平均价格 

```cpp
Numeric AvgPrice()
```

**说明：**

>   返回单根K线内的均价

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 平均价格 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("AvgPrice:" + Text(AvgPrice()));
    }
```
