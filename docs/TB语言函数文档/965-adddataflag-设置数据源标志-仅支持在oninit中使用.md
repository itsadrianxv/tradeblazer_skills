---
title: "AddDataFlag-设置数据源标志，仅支持在OnInit中使用"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=965"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "965"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# AddDataFlag-设置数据源标志，仅支持在OnInit中使用

### AddDataFlag-设置数据源标志，仅支持在OnInit中使用

```cpp
void AddDataFlag(Integer flag)
```

**说明：**

> 设置数据源标志，仅支持在OnInit中使用。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| flag   | Integer | [数据源标志](https://tbq3.tbquant.net/helper?search=%E6%95%B0%E6%8D%AE%E6%BA%90%E6%A0%87%E5%BF%97&type=search) ，Enum_Data_NotGenReport()返回的枚举表示数据源不参与生成报告 |

**返回值：** 无

**示例：**

```cpp
Events
    OnInit()
    {
        AddDataFlag(Enum_Data_RolloverBackWard());
        AddDataFlag(Enum_Data_AutoSwapPosition());
        AddDataFlag(Enum_Data_RolloverRealPrice());
        AddDataFlag(Enum_Data_IgnoreSwapSignalCalc());
    }
    
    OnBar(ArrayRef<Integer> indexs)
    {
        if(MarketPosition <>1 && Close > AvgPrice * 1.001)
        {
            Buy(0,Open);
        }
        if(MarketPosition <>-1 && Close < AvgPrice * 1.001)
        {
            SellShort(0,Open);
        }
    }
```
