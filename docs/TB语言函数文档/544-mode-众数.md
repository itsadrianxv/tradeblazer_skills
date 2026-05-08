---
title: "Mode-众数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=544"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "544"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Mode-众数

### Mode-众数

```cpp
Numeric Mode(Series<Numeric> Price, Numerice Length)
```

**说明：**

> 计算指定周期内的数值型序列值的众数;<br>
> 当序列值的CurrentBar小于Length时，该函数返回无效值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price  | Series&lt;Numeric&gt; | 用于求众数的值 |
| Length | Numeric | 需要计算的周期数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定周期内的数值型序列值的众数 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Range[0:DataCount - 1]
        {
            if(CurrentBar <= 100)
            {
                Numeric value = Mode(Open, 10);//求众数
                Print("Symbol:" + Symbol + ",Mode:" + Text(value));
            }
        }
    }
```
