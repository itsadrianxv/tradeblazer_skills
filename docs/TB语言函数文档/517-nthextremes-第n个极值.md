---
title: "NthExtremes-第N个极值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=517"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "517"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# NthExtremes-第N个极值

### NthExtremes-第N个极值

```cpp
Numeric NthExtremes(Series<Numeric> Price,Numeric Length,Numeric N,Bool bMax,NumericRef NthExtremeBar)
```

**说明：**

> 计算指定周期内的数值型序列值的N极值和N极值出现的回溯周期索引。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price      | Series&lt;Numeric&gt; | 用于求极值的值 |
| Length     | Numeric | 需要计算的周期数 |
| N          | Numeric | 要计算第几个极值 |
| bMax       | Bool | 计算类型参数，True - 求最大，False - 求最小,返回极值 |
| ExtremeBar | NumericRef | 引用参数，返回极值出现的回溯周期索引 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定周期内的数值型序列值的N极值 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Range[0:DataCount - 1]
        {
            if(CurrentBar <= 10)
            {    
                Numeric pos;
                Numeric value = NthExtremes(Open, 5, 2, True, pos);
                Print("Symbol:" + Symbol + ",NthExtremes max:" + Text(value) + ",index:" + Text(pos));
                value = NthExtremes(Open, 5, 2, False, pos);
                Print("Symbol:" + Symbol + ",NthExtremes min:" + Text(value) + ",index:" + Text(pos));
            }
        }
    }
```
