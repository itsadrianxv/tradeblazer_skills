---
title: "A_SubscribeTradeByCreateSource-根据操作源订阅委托"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=771"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "771"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_SubscribeTradeByCreateSource-根据操作源订阅委托

### A_SubscribeTradeByCreateSource-根据操作源订阅委托

```cpp
Bool A_SubscribeTradeByCreateSource(String createSource)
```

**说明：**

> 根据操作源订阅委托。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| createSource | String | 操作源 |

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
        //根据操作源订阅委托
        Bool ret = A_SubscribeTradeByCreateSource("myCreateSource");
        Print("A_SubscribeTradeByCreateSource:" + IIFString(ret, "True", "False"));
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
