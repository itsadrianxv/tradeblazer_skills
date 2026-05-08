---
title: "GetPlotStringValue-获取当前策略应用商品当前bar上的字符型指标值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1129"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1129"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetPlotStringValue-获取当前策略应用商品当前bar上的字符型指标值

### GetPlotStringValue-获取当前策略应用商品当前bar上的字符型指标值  

```cpp
String GetPlotStringValue(String strategyName,String plotName)
```

**说明：**

> 根据公式名、指标名获取当前策略应用商品当前bar上的字符型指标值。 

**参数：**

| 参数名       | 类型   | 说明   |
| ------------ | ------ | ------ |
| strategyName | String | 公式名 |
| plotName     | String | 指标名 |

**返回值：**

| 类型   | 说明                                     |
| ------ | ---------------------------------------- |
| String | 获取的字符型指标值，获取失败返回空字符串 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        PlotAuto("Bear Market","Bear Bear",high,blue); 
        String val = GetPlotStringValue(FormulaName, "Bear Market");
        Print("GetPlotStringValue:" + val);
    }
```
