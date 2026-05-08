---
title: "LinearRegArray-数组的线性回归"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=585"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "585"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# LinearRegArray-数组的线性回归

### LinearRegArray-数组的线性回归

```cpp
Bool LinearRegArray(ArrayRef<Numeric> arr,Numeric TgtBar,NumericRef LRSlope,NumericRef LRAngle,NumericRef LRIntercept,NumericRef LRValue)
```

**说明：**

> 计算指定数值型数组的线性回归;<br>
> 通过引用参数返回线形回归的各项计算值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr    | ArrayRef&lt;Numeric&gt; | 用于计算的数值型数组 |
| TgtPos | Numeric | <div style="width: 470pt">计算线形回归值的数组元素相对于数组最后一个元素的偏移位置，只对LRValue有影响，0为数组的最后一个，>0为之前的值，<0为之后的值 </div> |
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
    OnInit()
    {
        Array<Numeric> arr = [1,2,3,4,5,6,7,8,9,10];
        Numeric slope;
        Numeric angle;
        Numeric intercept;
        Numeric val;
        //线性回归
        Bool ret = LinearRegArray(arr, 4, slope, angle, intercept, val);
        Print("LinearRegArray,value:" + Text(val) + ",slope:" + Text(slope) + ",angle:" + Text(angle) + ",intercept:" + Text(intercept));
    }
```

**输出：**

> LinearRegArray,value:5,slope:-1,angle:-0.785398,intercept:10
