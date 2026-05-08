---
title: "NthLowerBar-第N低出现的Bar"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=520"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "520"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# NthLowerBar-第N低出现的Bar

### NthLowerBar-第N低出现的Bar

```cpp
Numeric NthLowerBar(Numeric Price,Numeric Length,Numeric N)
```

**说明：**

> 计算指定周期内的数值型序列值出现第N低值的回溯周期索引。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price  | Numeric | 用于求第N低值的值 |
| Length | Numeric | 计算指定的周期数，当N>Length或者N,Length为非正数时，返回值为-1 |
| N      | Numeric | 求第N低的N值,1为求最低值，2位求第二低的值 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 第N低值的回溯周期索引 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Range[0:DataCount - 1]
        {
            if(CurrentBar <= 10)
            {    
                Numeric index = NthLowerBar(Open, 5, 2);
                Print("Symbol:" + Symbol + ",NthLowerBar index:" + Text(index));
            }
        }
    }
```
