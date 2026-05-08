---
title: "A_SendOrder-账户下单操作"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=776"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "776"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_SendOrder-账户下单操作

### A_SendOrder-账户下单操作

```cpp
Bool A_SendOrder(Integer BuyOrSell,Integer EntryOrExit,Numeric Lot,Numeric Price, Integer accountIndex = 0)
```

**说明：**

> 针对当前策略应用的帐户、商品发送委托单，发送成功返回True,发送失败返回False。<br>
> 该函数可针对叠加商品进行处理，可用Data1.A_SendOrder(...)进行调用。<br>
> 该函数直接发单，不经过任何确认，并会在每次公式计算时发送，一般需要配合着仓位头寸进行条件处理，在不清楚运行机制的情况下，请慎用。<br>
> 注：不能使用于历史测试，仅适用于实时行情交易。<br>
> 注意！当图表关联多个账户时，该函数默认只对第一个账户发出委托！

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| BuyOrSell | Integer | 发送委托单的买卖类型，取值为Enum_Buy或Enum_Sell之一 |
| EntryOrExit | Integer | 发送委托单的开平仓类型，取值为Enum_Entry,Enum_Exit,Enum_ExitToday之一 |
| Lot    | Numeric | 委托单的交易数量 |
| Price  | Numeric | 委托单的交易价格 |
| accountIndex | Integer | 账户下标索引 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示发单成功，False表示发单失败 |

**示例：**

```cpp
Vars
    Global Integer sendCount(0);
    Global Integer fillCount(0);
Events
    OnReady()
    {
        //根据操作源订阅委托
        Bool ret = A_SubscribeTradeByCreateSource(A_GetOrderCreateSource);
        Print("A_SubscribeTradeByCreateSource:" + IIFString(ret, "True", "False"));
    }
  
    OnBar(ArrayRef<Integer> indexs)
    {
        if(BarStatus == 2 && sendCount == 0)
        {//发开仓单
            //针对当前策略应用的帐户、商品发送委托单
            Bool ret = A_SendOrder(Enum_Sell, Enum_Entry, 2, Q_BidPrice);
            Print("SellShort,A_SendOrder:" + IIFString(ret, "True", "False"));
            if(ret)
            {
                sendCount = sendCount + 1;
            }
        }
        if(BarStatus == 2 && sendCount > 0 && sendCount <= fillCount)
        {//发平仓单
            //针对当前策略应用的帐户、商品发送委托单
            Bool ret = A_SendOrder(Enum_Buy, Enum_Exit, 2, Q_AskPrice);
            Print("BuyToCover,A_SendOrder:" + IIFString(ret, "True", "False"));
            sendCount = -1;
        }
    }
  
    OnFill(FillRef ordFill)
    {
        fillCount = fillCount + 1;
        Print("fillCount:" + Text(fillCount));
    }
```
