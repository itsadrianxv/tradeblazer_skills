---
title: "DataFlag-获取数据源标志"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=966"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "966"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# DataFlag-获取数据源标志

### DataFlag-获取数据源标志 

```cpp
Integer DataFlag()
```

**说明：**

> 获取数据源标志。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | <a href="/helper?product_id=999&search=数据源标志&type=search" target=_blank>数据源标志</a> |

**示例：**

```cpp
Events
    OnInit()
    {
        //获取数据源标志
        Print("DataFlag:" + Text(DataFlag()));
        //设置数据源标志
        AddDataFlag(Enum_Data_RolloverBackWard);
        AddDataFlag(Enum_Data_RolloverRealPrice);
        AddDataFlag(Enum_Data_IgnoreSwapSignalCalc);
        AddDataFlag(Enum_Data_AutoSwapPosition);
        //获取数据源标志
        Print("DataFlag:" + Text(DataFlag()));
        Print("BitHas:" + IIFString(BitHas(DataFlag, Enum_Data_RolloverBackWard),"True","False"));
        Print("BitHas:" + IIFString(BitHas(DataFlag, Enum_Data_RolloverRealPrice),"True","False"));
        Print("BitHas:" + IIFString(BitHas(DataFlag, Enum_Data_IgnoreSwapSignalCalc),"True","False"));
        Print("BitHas:" + IIFString(BitHas(DataFlag, Enum_Data_AutoSwapPosition),"True","False"));
    }
```
