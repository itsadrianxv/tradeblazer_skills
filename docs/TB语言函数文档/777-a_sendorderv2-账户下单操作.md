---
title: "A_SendOrderV2-账户下单操作"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=777"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "777"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_SendOrderV2-账户下单操作

### A_SendOrderV2-账户下单操作

```cpp
Integer A_SendOrderV2(OrderRequest request, ArrayRef<Integer> orderId, Integer accountIndex = 0)
```

**说明：**

> 账户下单操作。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| request | OrderRequest | 报单请求 |
| orderId |  ArrayRef&lt;Integer&gt; | 委托单索引 |
| accountIndex | Integer | 账户下标索引 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | <a href="/helper?product_id=999&search=错误信息枚举值&type=search" target=_blank>错误信息枚举值</a>，如：Enum_Error_Null、Enum_Error_AccountInitialzing、Enum_Error_AutoTradeDisabled、Enum_Error_NotExist、Enum_Error_SignalIgnore、Enum_Error_InvalidParam、Enum_Error_NetError、Enum_Error_InvalidAccount、Enum_Error_Unknown |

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
            OrderRequest request;
            request.side = Enum_Buy;
            request.combOffset = Enum_Entry;
            request.createSource = A_GetOrderCreateSource;
            request.price = Q_AskPrice;
            request.symbol = Symbol;
            request.theoryPrice = Q_AskPrice;
            request.userNote = "A_SendOrderV2";
            request.volume = 2;
            Print("request:" + request.toString());
            Array<Integer> orders;
            Integer iret = A_SendOrderV2(request, orders);//账户下单操作
            Print("Buy,A_SendOrderV2:" + Text(iret) + "," + TextArray(orders));
            if(iret == 0)
            {
                sendCount = sendCount + 1;
            }
            if(iret == Enum_Error_SignalIgnore)
            {
                ClearTradeFlag(Enum_Trade_Ignore_Buy());
            }
        }
        if(BarStatus == 2 && sendCount > 0 && sendCount <= fillCount)
        {//发平仓单
            OrderRequest request;
            request.side = Enum_Sell;
            request.combOffset = Enum_Exit;
            request.createSource = A_GetOrderCreateSource;
            request.price = Q_BidPrice;
            request.symbol = Symbol;
            request.theoryPrice = Q_BidPrice;
            request.userNote = "A_SendOrderV2";
            request.volume = 2;
            Print("request:" + request.toString());
            Array<Integer> orders;
            Integer iret = A_SendOrderV2(request, orders);//账户下单操作
            Print("Sell,A_SendOrderV2:" + Text(iret) + "," + TextArray(orders));
            sendCount = -1;
            if(iret == Enum_Error_SignalIgnore)
            {
                ClearTradeFlag(Enum_Trade_Ignore_Sell());
            }
        }
    }
  
    OnFill(FillRef ordFill)
    {
        fillCount = fillCount + 1;
        Print("fillCount:" + Text(fillCount));
    }
```
