---
title: "GetPlotNames-获取指定策略输出指标关键字结合"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=2924"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "2924"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetPlotNames-获取指定策略输出指标关键字结合

### 44.12 GetPlotNames-获取指定策略输出指标关键字结合

```
Integer GetPlotNames(String strategyName, ArrayRef<String> plotNames)
```

**说明：**

> 根据策略名称获取该策略运行时所有指标名称

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| strategyName  | String |策略名称|
| plotNames    | ArrayRef<String>   |出参，返回了指定策略所有指标名称|

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer |返回指标名称数量|

**示例：**

```
Events
    OnInit()
    {
        Array<String> formNames;
        GetFormulaNames(formNames);
        Print(TextArray(formNames));
    }
```
