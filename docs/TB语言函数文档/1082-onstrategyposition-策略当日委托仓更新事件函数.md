---
title: "OnStrategyPosition-策略当日委托仓更新事件函数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1082"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1082"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# OnStrategyPosition-策略当日委托仓更新事件函数

### OnStrategyPosition-策略当日委托仓更新事件函数

```cpp
void OnStrategyPosition(PositionRef evposition)
```

**说明：**

> 策略当日委托仓更新事件函数（没有昨仓）。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| evposition | PositionRef | 更新的账户仓结构体 |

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
    OnBar(ArrayRef<Integer> indexs)
    {
        AvgValue1 = AverageFC(Close,FastLength);
        AvgValue2 = AverageFC(Close,SlowLength);

        If(MarketPosition <>1 && AvgValue1[1] > AvgValue2[1])
        {
            Buy(0, Open);
        }
        
        If(MarketPosition <>-1 && AvgValue1[1] < AvgValue2[1])
        {
            SellShort(0, Open, Enum_Signal_NotSend);
        }    
    }    

    OnStrategyPosition(PositionRef pos)
    {
        Print("OnStrategyPosition:" + Text(pos));
    }
```
