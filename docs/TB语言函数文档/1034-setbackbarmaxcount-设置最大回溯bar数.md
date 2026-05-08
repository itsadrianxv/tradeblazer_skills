---
title: "SetBackBarMaxCount-设置最大回溯bar数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1034"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1034"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetBackBarMaxCount-设置最大回溯bar数

### SetBackBarMaxCount-设置序列变量最大回溯bar数

```cpp
void SetBackBarMaxCount(Integer count)
```

**说明：**

> 设置最大回溯bar数，用于序列变量预分配内存，不能比序列变量实际最大回溯bar数小。系统默认设置序列变量最大回溯bar数为10000。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| count  | Integer | 最大回溯bar数 |

**返回值：** 无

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
        //设置最大回溯bar数，用于序列变量预分配内存，不能比序列变量实际最大回溯bar数小
        SetBackBarMaxCount(45);
    }
  
    OnBar(ArrayRef<Integer> indexs)
    {
        AvgValue1 = AverageFC(Close,FastLength);
        AvgValue2 = AverageFC(Close,SlowLength);
        PlotNumeric("MA1",AvgValue1);
        PlotNumeric("MA2",AvgValue2);        
  
        If(MarketPosition <>1 && AvgValue1[1] > AvgValue2[1])
        {
            Buy(0,Open);
        }
        
        If(MarketPosition <>-1 && AvgValue1[1] < AvgValue2[1])
        {
            SellShort(0,Open);
        }
    }
```
