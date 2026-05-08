---
title: "MidPoint-求中点"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=956"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "956"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# MidPoint-求中点

### MidPoint-求中点

```cpp
Numeric MidPoint(Numeric Price,Numeric Length)
```

**说明：**

> 该函数计算指定周期内的数值型序列值的中点值。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price  | Numeric | 用于求中点的值 |
| Length | Numeric | 需要计算的周期数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定周期内的数值型序列值的中点值 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("MidPoint:" + Text(MidPoint(Open, 10)));
    }
```
