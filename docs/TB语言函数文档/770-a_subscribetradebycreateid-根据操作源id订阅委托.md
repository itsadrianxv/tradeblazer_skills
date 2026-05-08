---
title: "A_SubscribeTradeByCreateId-根据操作源ID订阅委托"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=770"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "770"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_SubscribeTradeByCreateId-根据操作源ID订阅委托

### A_SubscribeTradeByCreateId-根据操作源ID订阅委托

```cpp
Bool A_SubscribeTradeByCreateId(Integer sourceId)
```

**说明：**

> 根据操作源ID订阅委托。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| sourceId | Integer | <a href="/helper?product_id=999&search=操作源ID&type=search" target=_blank>操作源ID</a>，如： Enum_Trade_Source_ALL 、 Enum_Trade_Source_Algo 、 Enum_Trade_Source_Program 、 Enum_Trade_Source_Extra 、 Enum_Trade_Source_Manual 、 Enum_Trade_Source_Monitor 、 Enum_Trade_Source_Helper 、 Enum_Trade_Source_TBPY |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示订阅委托成功，False表示订阅委托失败 |

**示例：**

```cpp
Vars
    Global Integer sendCount(0);
Events
    OnReady()
    {
        //根据操作源ID订阅委托
        Bool ret = A_SubscribeTradeByCreateId(Enum_Trade_Source_Program);
        Print("A_SubscribeTradeByCreateId:" + IIFString(ret, "True", "False"));
    }
  
    OnBar(ArrayRef<Integer> indexs)
    {
        if(BarStatus == 2 && sendCount == 0)
        {//发开仓单
            Array<Integer> buyOrders;
            //指定账户指定合约开多头单
            Bool ret = A_Buy(Symbol, 1, Q_AskPrice, buyOrders, "", "myCreateSource");
            Print("A_Buy:" + IIFString(ret, "True", "False") + "," + TextArray(buyOrders));
            if(ret)
            {
                sendCount = sendCount + 1;
            }
        }
    }
  
    OnOrder(OrderRef ord)
    {
        Print("OnOrder:" + Text(ord));
    }
  
    OnFill(FillRef ordFill)
    {
        Print("OnFill:" + Text(ordFill));
    }
```
