---
title: "A_DeleteAccountOrder-撤掉账户下指定合约的所有未成交单"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=785"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "785"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_DeleteAccountOrder-撤掉账户下指定合约的所有未成交单

### A_DeleteAccountOrder-撤掉账户下指定合约的所有未成交单

```cpp
Bool A_DeleteAccountOrder(String symbol, Integer accountIndex = 0)
```

**说明：**

> 撤账户指定合约的所有未成交单。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbol | String | 合约代码 |
| accountIndex | Integer | 账户下标索引 |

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
            Bool ret = A_DeleteAccountOrder(Symbol, 0);//撤账户的所有未成交单
            Print("A_DeleteAccountOrder:" + IIFString(ret, "True", "False"));
            StopTimer(cancelId);
        }
    }
```
