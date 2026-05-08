---
title: "GetPlotIntegerValue-获取当前策略应用商品当前bar上的整型指标值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1127"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1127"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetPlotIntegerValue-获取当前策略应用商品当前bar上的整型指标值

### GetPlotIntegerValue-获取当前策略应用商品当前bar上的整型指标值 

```cpp
Integer GetPlotIntegerValue(String strategyName,String plotName)
```

**说明：**

> 根据公式名、指标名获取当前策略应用商品当前bar上的整型指标值。 

**参数：**

| 参数名       | 类型   | 说明   |
| ------------ | ------ | ------ |
| strategyName | String | 公式名 |
| plotName     | String | 指标名 |

**返回值：**

| 类型    | 说明                                                         |
| ------- | ------------------------------------------------------------ |
| Integer | 获取的整型指标值，获取失败返回整型<a href="/helper?product_id=999&search=无效值&type=search" target=_blank>无效值</a> InvalidInteger |

**示例：**

```cpp
Vars
    Plot plt;

Events
    OnBar(ArrayRef<Integer> indexs)
    {
        plt.line("currentbar",CurrentBar);
        Integer val = GetPlotIntegerValue(FormulaName, "currentbar");
        Print("GetPlotIntegerValue:" + Text(val));
    }
```
