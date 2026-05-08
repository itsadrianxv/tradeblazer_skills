---
title: "GetPlotBoolValue-获取当前策略应用商品当前bar上的布尔型指标值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1126"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1126"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetPlotBoolValue-获取当前策略应用商品当前bar上的布尔型指标值

### GetPlotBoolValue-获取当前策略应用商品当前bar上的布尔型指标值 

```cpp
Bool GetPlotBoolValue(String strategyName,String plotName)
```

**说明：**

> 根据公式名、指标名获取当前策略应用商品当前bar上的布尔型指标值。 

**参数：**

| 参数名       | 类型   | 说明   |
| ------------ | ------ | ------ |
| strategyName | String | 公式名 |
| plotName     | String | 指标名 |

**返回值：**

| 类型 | 说明                                  |
| ---- | ------------------------------------- |
| Bool | 获取的布尔型指标值，获取失败返回False |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        PlotAuto("Close > AvgPrice", Close > AvgPrice, High);
        Bool ret = GetPlotBoolValue(FormulaName, "Close > AvgPrice");
        Print("GetPlotBoolValue:" + IIFString(ret, "True", "False"));
    }
```
