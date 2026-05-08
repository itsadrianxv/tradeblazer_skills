---
title: "A_DeleteOrderV2-撤指定报单索引的委托单"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=783"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "783"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_DeleteOrderV2-撤指定报单索引的委托单

### A_DeleteOrderV2-撤指定报单索引的委托单

```cpp
Integer A_DeleteOrderV2(Integer orderId, String cancelSource = "")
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
| Integer | <a href="/helper?product_id=999&search=错误信息枚举值&type=search" target=_blank>错误信息枚举值</a>，如：Enum_Error_Null、Enum_Error_AccountInitialzing、Enum_Error_AutoTradeDisabled、Enum_Error_NotExist、Enum_Error_SignalIgnore、Enum_Error_InvalidParam、Enum_Error_NetError、Enum_Error_InvalidAccount、Enum_Error_Unknown |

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
                //撤指定报单索引的委托单
                Integer iret = A_DeleteOrderV2(orderIds[i]);
                Print("A_DeleteOrderV2:" + Text(iret));
            }
            StopTimer(cancelId);
        }
    }
```
