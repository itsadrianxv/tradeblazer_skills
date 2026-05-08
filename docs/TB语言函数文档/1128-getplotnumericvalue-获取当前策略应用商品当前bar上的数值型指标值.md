---
title: "GetPlotNumericValue-获取当前策略应用商品当前bar上的数值型指标值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1128"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1128"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetPlotNumericValue-获取当前策略应用商品当前bar上的数值型指标值

### GetPlotNumericValue-获取当前策略应用商品当前bar上的数值型指标值 

```cpp
Numeric GetPlotNumericValue(String strategyName,String plotName)
```

**说明：**

> 根据公式名、指标名获取当前策略应用商品当前bar上的数值型指标值。 

**参数：**

| 参数名       | 类型   | 说明   |
| ------------ | ------ | ------ |
| strategyName | String | 公式名 |
| plotName     | String | 指标名 |

**返回值：**

| 类型    | 说明                                                         |
| ------- | ------------------------------------------------------------ |
| Numeric | 获取的数值型指标值，获取失败返回数值型<a href="/helper?product_id=999&search=无效值&type=search" target=_blank>无效值</a> InvalidNumeric |

**示例：**

```cpp
Vars
    Plot plt;

Events
    OnBar(ArrayRef<Integer> indexs)
    {
        plt.line("Close",Close);
        Numeric val = GetPlotNumericValue(FormulaName, "Close");
        Print("GetPlotNumericValue:" + Text(val));
    }
```
