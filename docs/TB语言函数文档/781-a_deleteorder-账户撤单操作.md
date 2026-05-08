---
title: "A_DeleteOrder-账户撤单操作"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=781"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "781"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_DeleteOrder-账户撤单操作

### A_DeleteOrder-账户撤单操作

```cpp
Bool A_DeleteOrder(Integer orderId = 0, Integer accountIndex = 0)
```

**说明：**

> 针对当前策略应用的帐户、商品发送撤单指令，发送成功返回True,发送失败返回False。<br>
> 该函数可针对叠加商品进行处理，可用Data1.A_DeleteOrder(...)进行调用。<br>
> 该函数直接发单，不经过任何确认，并会在每次公式计算时发送，一般需要配合着仓位头寸进行条件处理，在不清楚运行机制的情况下，请慎用。<br>
> 注：不能使用于历史测试，仅适用于实时行情交易。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| orderId | Integer | 所要撤委托单的委托单号，orderId为0时撤该帐户，该商品所有未成交委托单 |
| accountIndex | Integer | 账户下标索引 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示发送成功，False表示发送失败 |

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
                Print("accountId:" + A_AccountID(0) + ",orderId:" + Text(orderIds[i]));
                //针对当前策略应用的帐户、商品发送撤单指令
                ret = A_DeleteOrder(orderIds[i], 0);
                Print("A_DeleteOrder:" + IIFString(ret, "True", "False"));
            }
            StopTimer(cancelId);
        }
    }
```
