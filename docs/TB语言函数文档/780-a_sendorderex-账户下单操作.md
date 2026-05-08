---
title: "A_SendOrderEx-账户下单操作"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=780"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "780"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_SendOrderEx-账户下单操作

### A_SendOrderEx-账户下单操作

```cpp
Bool A_SendOrderEx(OrderRequest request, ArrayRef<Integer> orderId, Integer accountIndex = 0)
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
            //账户下单操作
            Bool ret = A_SendOrderEx(request, orders);
            Print("Buy,A_SendOrderEx:" + IIFString(ret, "True", "False") + "," + TextArray(orders));
            if(ret)
            {
                sendCount = sendCount + 1;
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
            //账户下单操作
            Bool ret = A_SendOrderEx(request, orders);
            Print("Sell,A_SendOrderEx:" + IIFString(ret, "True", "False") + "," + TextArray(orders));
            sendCount = -1;
        }
    }
  
    OnFill(FillRef ordFill)
    {
        fillCount = fillCount + 1;
        Print("fillCount:" + Text(fillCount));
    }
```
