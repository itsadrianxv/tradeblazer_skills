---
title: "NthHigher-第N高的值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=519"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "519"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# NthHigher-第N高的值

### NthHigher-第N高的值

```cpp
Numeric NthHigher(Numeric Price,Numeric Length,Numeric N)
```

**说明：**

> 计算指定周期内的数值型序列值的第N高值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price  | Numeric | 用于求第N高值的值 |
| Length | Numeric | 计算指定的周期数，当N>Length或者N,Length为非正数时，返回值为-1 |
| N      | Numeric | 求第N高的N值,1为求最高值，2位求第二高的值 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定周期内的数值型序列值的第N高值 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Range[0:DataCount - 1]
        {
            if(CurrentBar <= 10)
            {    
                Numeric value = NthHigher(Open, 5, 2);
                Print("Symbol:" + Symbol + ",NthHigher value:" + Text(value));
            }
        }
    }
```
