---
title: "CrossUnder-求是否下穿"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=950"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "950"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# CrossUnder-求是否下穿

### CrossUnder-求是否下穿 

```cpp
Bool CrossUnder(Series<Numeric> Price1,Series<Numeric> Price2)
```

**说明：**

> 该函数返回Price1数值型序列值是否下破Price2数值型序列值。<br>
> 注意：在使用判断穿越的函数时，要尽量避免使用例如close等不确定的元素，否则会导致信号消失，一般情况下，Close可以改用High和Low分别判断向上突破（函数CrossOver）和向下突破（函数CrossUnder）。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price1 | Series&lt;Numeric&gt; | 求交叉的数据源1 |
| Price2 | Series&lt;Numeric&gt; | 求交叉的数据源2 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 下穿返回True，否则返回False |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Bool ret = CrossUnder(Close, AvgPrice);
        Print(" CrossUnder:" + IIFString(ret, "True", "False"));
    }
```
