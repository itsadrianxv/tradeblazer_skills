---
title: "GetPlotOptions-获取指定策略下指定指标的设置属性信息"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=2925"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "2925"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetPlotOptions-获取指定策略下指定指标的设置属性信息

### 44.13 GetPlotOptions-获取指定策略下指定指标的设置属性信息 

```
Integer GetPlotOptions(String strategyName, String plotName, MapRef<String, Numeric> props)
Integer GetPlotOptions(String strategyName, String plotName, MapRef<String, Integer> props)
Integer GetPlotOptions(String strategyName, String plotName, MapRef<String, Bool> props)
Integer GetPlotOptions(String strategyName, String plotName, MapRef<String, String> props)
```

**说明：**

> 获取指定策略下指定指标的运行时设置的所有属性信息

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| strategyName  | String |策略名称|
| plotName    | String   |指标名称|
| props    | MapRef<String,Numeric>、MapRef<String,Integer>、MapRef<String,Bool>、MapRef<String,String>   |指标设置属性名称和值集合|

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer |返回设置属性数量|

**示例：**

```
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Array<String> formNames;
        GetFormulaNames(formNames);
        Integer i = 0;
        For i = 0 To GetArraySize(formNames) - 1
        {
            Array<String> plotNames;
            getPlotNames(formNames[i],plotNames);
            Integer j = 0;
            For j = 0 To GetArraySize(plotNames) - 1
            {
                Commentary("FormulaName = "+formNames[i] + ",PlotName = " + plotNames[j]);
                
                Map<String,Numeric> numProps;
                GetPlotOptions(formNames[i],plotNames[j],numProps);
                if(GetMapSize(numProps) > 0)
                {
                    Commentary("numProps = "+TextMap(numProps));
                }
                
                Map<String,Integer> intProps;
                GetPlotOptions(formNames[i],plotNames[j],intProps);
                
                if(GetMapSize(intProps) > 0)
                {
                    Commentary("intProps = "+TextMap(intProps));
                }
                
                Map<String,Bool> boolProps;
                GetPlotOptions(formNames[i],plotNames[j],boolProps);
                
                if(GetMapSize(boolProps) > 0)
                {
                    Commentary("boolProps = "+TextMap(boolProps));
                }
                
                Map<String,String> strProps;
                GetPlotOptions(formNames[i],plotNames[j],strProps);
                
                if(GetMapSize(strProps) > 0)
                {
                    Commentary("strProps = "+TextMap(strProps));
                }
            }
        }
    }
```
