---
title: "A_GetLastOpenOrderIndex-返回指定帐户下当前商品的最后一个未成交委托单索引"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=732"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "732"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_GetLastOpenOrderIndex-返回指定帐户下当前商品的最后一个未成交委托单索引

### A_GetLastOpenOrderIndex-返回指定帐户下当前商品的最后一个未成交委托单索引

```cpp
Integer A_GetLastOpenOrderIndex(Integer BuyOrSell,Integer EntryOrExit, Integer accountIndex = 0)
```

**说明：**

> 返回当前策略应用的帐户下当前商品的最后一个未成交委托单索引，按输入参数为条件。<br>
> 如果返回值不等于InvalidInteger，即为有效，可通过该索引获取相关的委托单状态，价格，数量等信息。<br>
> 注：不能使用于历史测试，仅适用于实时行情交易。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| BuyOrSell | Integer | 发送委托单的 <a href="/helper?product_id=999&search= 买卖类型 &type=search" target=_blank> 买卖类型 </a>，取值为Enum_Buy或Enum_Sell之一 |
| EntryOrExit | Integer | 发送委托单的 <a href="/helper?product_id=999&search= 开平仓类型&type=search" target=_blank> 开平仓类型</a>，取值为Enum_Entry,Enum_Exit,Enum_ExitToday之一 |
| accountIndex | Integer | 账户下标索引 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 最后一个未成交委托单索引 |

**示例：**

```cpp
Events
    OnReady()
    {
        Integer i;
        Integer index;
        For i = 0 To A_AccountCount - 1
        {
            Range[0:DataCount - 1]
            {
                Print(A_AccountID(i) + "," + Symbol);
                //返回当前策略应用的帐户下当前商品的最后一个未成交委托单索引
                index = A_GetLastOpenOrderIndex(Enum_Buy, Enum_Entry, i);
                Print("A_GetLastOpenOrderIndex:" + Text(index));
                index = A_GetLastOpenOrderIndex(Enum_Sell, Enum_Exit, i);
                Print("A_GetLastOpenOrderIndex:" + Text(index));
            }
        }
    }
```
