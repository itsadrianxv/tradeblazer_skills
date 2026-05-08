---
title: "OnSignal-代理信号事件"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1078"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1078"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# OnSignal-代理信号事件

### OnSignal-代理信号事件

```cpp
void OnSignal(ArrayRef<Signal> sig)
```

**说明：**

> 代理信号事件，该事件会接管当前策略单元的所有信号，用户要在该事件内处理要不要发单。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| sig    | ArrayRef&lt;Signal&gt; | 更新的信号结构体 |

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
    OnSignal(ArrayRef<Signal> sigs)
    {
        Print("OnSignal:" + TextArray(sigs));
        Integer i = 0;
        For i = 0 To GetArraySize(sigs) - 1
        {
            SignalRef sig = sigs[i];
            If(!BitHas(sig.flag, Enum_Signal_NotSend) && QuoteStatus == Enum_QuoteStatus_RealTime)
            {
                Array<Integer> orders;
                Bool ret = A_SendOrderEx(sig.side, sig.combOffset, sig.volume, sig.price, orders);
                Print("A_SendOrderEx:" + IIFString(ret,"True","False"));
            }
        }
    }
```
