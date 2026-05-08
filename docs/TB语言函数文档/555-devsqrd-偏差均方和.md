---
title: "DevSqrd-偏差均方和"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=555"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "555"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# DevSqrd-偏差均方和

### DevSqrd-偏差均方和

```cpp
Numeric DevSqrd(Series<Numeric> Price,Numeric Length)
```

**说明：**

> 计算指定周期内的数值型序列值的偏差均方和;<br>
> 当序列值的CurrentBar小于Length时，该函数返回无效值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price    | Series&lt;Numeric&gt; | 用于求趋势平滑的值 |
| Length   | Numeric | 需要计算的周期数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定周期内的数值型序列值的偏差均方和 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Range[0:DataCount - 1]
        {
            if(CurrentBar <= 10)
            {
                Numeric value = DevSqrd(High, 5);//求偏差均方和
                Print("Symbol:" + Symbol + ",DevSqrd:" + Text(value)); 
            }
        }
    }
```
