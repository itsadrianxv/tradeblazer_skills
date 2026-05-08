---
title: "MaxBarsBack-获得当前策略应用所需的最大回溯Bar数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1035"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1035"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# MaxBarsBack-获得当前策略应用所需的最大回溯Bar数

### MaxBarsBack-获得当前策略应用所需的最大回溯Bar数 

```cpp
Integer MaxBarsBack()
```

**说明：**

> 获得当前策略应用所需的最大回溯Bar数。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 当前策略应用所需的最大回溯Bar数 |

**示例：**

```cpp
Params
    Numeric FastLength(5);// 短期指数平均线参数
    Numeric SlowLength(20);// 长期指数平均线参数
Vars
    Series<Numeric> AvgValue1; 
    Series<Numeric> AvgValue2;
Events
    Oninit()
    {
        //获得当前策略应用所需的最大回溯Bar数
        Print("MaxBarsBack:" + Text(MaxBarsBack()));
    }
  
    OnBar(ArrayRef<Integer> indexs)
    {
        AvgValue1 = AverageFC(Close,FastLength);
        //获得当前策略应用所需的最大回溯Bar数
        Print("MaxBarsBack:" + Text(MaxBarsBack()));
        AvgValue2 = AverageFC(Close,SlowLength);
        //获得当前策略应用所需的最大回溯Bar数
        Print("MaxBarsBack:" + Text(MaxBarsBack()));
        PlotNumeric("MA1",AvgValue1);
        PlotNumeric("MA2",AvgValue2);        
    }
```
