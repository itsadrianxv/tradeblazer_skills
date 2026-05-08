---
title: "OnFill-成交更新驱动"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1080"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1080"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# OnFill-成交更新驱动

### OnFill-成交更新驱动 

```cpp
void OnFill(FillRef ordFill)
```

**说明：**

> 成交更新时驱动。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| ordFill | FillRef | 表示更新的成交结构体 |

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

    OnFill(FillRef ordFill)
    {
        Print("OnFill:" + Text(ordFill));
    }
```
