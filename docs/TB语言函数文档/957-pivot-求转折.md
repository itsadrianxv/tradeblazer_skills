---
title: "Pivot-求转折"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=957"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "957"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Pivot-求转折

### Pivot-求转折 

```cpp
Bool Pivot(Series<Numeric> Price,Numeric Length,Numeric LeftStrength,Numeric RightStrength,Numeric Instance,Numeric HiLo,NumericRef PivotPrice,NumericRef PivotBar)
```

**说明：**

> 该函数计算指定周期内的数值型序列值的转折点。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price         | Series&lt;Numeric&gt; | 用于求转折的值 |
| Length        | Numeric         | 需要计算的周期数 |
| LeftStrength  | Numeric         | 转折点左边需要的Bar数目，必须小于Length |
| RightStrength | Numeric         | 转折点右边需要的Bar数目，必须小于Length |
| Instance      | Numeric         | 设置返回哪一个波峰点，1 - 最近的波峰点，2 - 倒数第二个，以此类推 |
| HiLo          | Numeric         | 设置求转折的计算类型，1 - 求高点, -1 - 求低点 |
| PivotPrice    | NumericRef      | 引用参数，转折点的Price值 |
| PivotBar      | NumericRef      | 引用参数，转折点出现的Bar到当前Bar的回溯周期索引 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 找到转折点返回True,无转折点返回False |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Numeric PivotPrice;
        Numeric PivotBar;
        Bool ret = Pivot(Close,10,1,1,1,1,PivotPrice, PivotBar);
        Print("Pivot:" + IIFString(ret, "True", "False") + "," + Text(PivotPrice) + "," + Text(PivotBar));
    }
```
