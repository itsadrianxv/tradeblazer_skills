---
title: "OnOrder-委托更新驱动"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1079"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1079"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# OnOrder-委托更新驱动

### OnOrder-委托更新驱动 

```cpp
void OnOrder(OrderRef ord)
```

**说明：**

> 委托更新驱动。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| ord    | OrderRef | 表示更新的委托结构体 |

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
    
    OnOrder(OrderRef ord)
    {
        Print("OnOrder:" + Text(ord));
    }
```
