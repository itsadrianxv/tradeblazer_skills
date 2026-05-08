---
title: "Summation-求和"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=533"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "533"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Summation-求和

### Summation-求和

```cpp
Numeric Summation(Series<Numeric> Price,Numeric Length)
```

**说明：**

> 计算指定周期内的数值型序列值之和;<br>
> 当序列值的CurrentBar小于Length时，该函数返回无效值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price  | Series&lt;Numeric&gt; | 用于求和的值 |
| Length | Numeric | 需要计算的周期数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定周期内的数值型序列值之和 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Range[0:DataCount - 1]
        {
            if(CurrentBar <= 10)
            {
                Numeric value = Summation(High, 5);
                Print("Symbol:" + Symbol + ",Summation:" + Text(value));
            }
        }
    }
```
