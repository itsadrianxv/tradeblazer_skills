---
title: "LinearReg-线性回归"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=580"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "580"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# LinearReg-线性回归

### LinearReg-线性回归

```cpp
Bool LinearReg(Series<Numeric> Price,Numeric Length,Numeric TgtBar,NumericRef LRSlope,NumericRef LRAngle,NumericRef LRIntercept,NumericRef LRValue)
```

**说明：**

> 该函数计算指定周期内的数值型序列值的线性回归；<br>
> 通过引用参数返回线形回归的各项计算值；<br>
> 当序列值的CurrentBar小于Length时，该函数无效。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ----------------- | ---- |
| Price  | Series&lt;Numeric&gt; | 用于求线形回归的值 |
| Length | Numeric | 需要计算的周期数 |
| TgtBar | Numeric | <div style="width: 490pt">计算历史或未来的Bar的线形回归值，只对LRValue有影响，0为当前Bar，>0为历史的Bar，<0为未来的Bar </div> |
| LRSlope | NumericRef | 引用参数，返回线形回归的斜率值 |
| LRAngle | NumericRef | 引用参数，返回线形回归的角度 |
| LRIntercept | NumericRef | 引用参数，返回线形回归的Y轴截距 |
| LRValue | NumericRef | 引用参数，返回线形回归的值 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示返回值有效，False表示返回值无效 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Range[0:DataCount - 1]
        {
            if(CurrentBar <= 10)
            {
                Numeric slope;
                Numeric angle;
                Numeric intercept;
                Numeric val;
                Bool ret = LinearReg(High, 5, 0, slope, angle, intercept, val);//求线性回归
                Print("Symbol:" + Symbol + ",LinearReg:" + IIFString(ret, "True", "False") + ",value:" + Text(val) + ",slope:" + Text(slope) + ",angle:" + Text(angle) + ",intercept:" + Text(intercept));
            }
        }
    }
```
