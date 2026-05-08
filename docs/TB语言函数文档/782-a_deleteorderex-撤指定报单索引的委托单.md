---
title: "A_DeleteOrderEx-撤指定报单索引的委托单"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=782"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "782"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_DeleteOrderEx-撤指定报单索引的委托单

### A_DeleteOrderEx-撤指定报单索引的委托单

```cpp
Bool A_DeleteOrderEx(Integer orderId, String cancelSource = "")
```

**说明：**

> 撤指定报单索引的委托单。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| orderId | Integer | 报单索引 |
| cancelSource | String | 撤单源或撤单原因 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示成功，False表示失败 |

**示例：**

```cpp
Vars
    Global Integer cancelId;
    Global Bool openOrder(False);
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        if(BarStatus == 2 && !openOrder)
        {//发开仓单
            //针对当前策略应用的帐户、商品发送委托单
            Bool ret = A_SendOrder(Enum_Sell, Enum_Entry, 2, Q_UpperLimit, 0);
            Print("SellShort,A_SendOrder:" + IIFString(ret, "True", "False"));
            if(ret)
            {
                openOrder = True;
            }
            cancelId=createTimer(5000);
        }
    }
  
    OnTimer(Integer tid,Integer intervalMillsecs)
    {
        if(tid == cancelId)
        {//撤单
            Array<Integer> orderIds;
            //获取未完成的报单数组
            Bool ret = A_GetUnFillOrderIDs(orderIds, "", 0);
            Integer i;
            For i = 0 To GetArraySize(orderIds) - 1
            {
                Print("accountIndex:" + A_AccountID(0) + ",orderId:" + Text(orderIds[i]));
                ret = A_DeleteOrderEx(orderIds[i]);//撤指定报单索引的委托单
                Print("A_DeleteOrderEx:" + IIFString(ret, "True", "False"));
            }
            StopTimer(cancelId);
        }
    }
```
