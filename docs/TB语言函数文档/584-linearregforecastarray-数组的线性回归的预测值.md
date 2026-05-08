---
title: "LinearRegForecastArray-数组的线性回归的预测值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=584"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "584"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# LinearRegForecastArray-数组的线性回归的预测值

### LinearRegForecastArray-数组的线性回归的预测值

```cpp
Numeric LinearRegForecastArray(ArrayRef<Numeric> arr,Numeric TgtPos)
```

**说明：**

> 计算数组的线性回归的预测值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr    | ArrayRef&lt;Numeric&gt; | 用于计算的数值型数组 |
| TgtPos | Numeric | <div style="width: 500pt">计算线形回归值的数组元素相对于数组最后一个元素的偏移位置，0为数组的最后一个，>0为之前的值，<0为之后的值 </div>|

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 数组的线性回归的预测值 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> arr = [1,2,3,4,5,6,7,8,9,10];
        Numeric val = LinearRegForecastArray(arr, 4);//线性回归预测值
        Print("LinearRegForecastArray,value:" + Text(val));
    }
```

**输出：**

> LinearRegForecastArray,value:5
