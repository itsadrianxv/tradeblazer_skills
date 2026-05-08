---
title: "Extremes-极值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=516"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "516"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Extremes-极值

### Extremes-极值

```cpp
Numeric Extremes(Series<Numeric> Price,Numeric Length,Bool bMax,NumericRef ExtremeBar)
```

**说明：**

> 计算指定周期内的数值型序列值的极值和极值出现的回溯周期值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price      | Series&lt;Numeric&gt; | 用于求极值的值 |
| Length     | Numeric | 需要计算的周期数 |
| bMax       | Bool | 计算类型参数，True - 求最大，False - 求最小,返回极值 |
| ExtremeBar | NumericRef | 引用参数，返回极值出现的回溯周期索引 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定周期内的数值型序列值的极值 |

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
                Numeric value = Extremes(Open, 5, True, pos);
                Print("Symbol:" + Symbol + ",Extremes max:" + Text(value) + ",index:" + Text(pos));
                value = Extremes(Open, 5, False, pos);
                Print("Symbol:" + Symbol + ",Extremes min:" + Text(value) + ",index:" + Text(pos));
            }
        }
    }
```
