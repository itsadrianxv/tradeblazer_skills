---
title: "A_GetOrder-获取报单的详细信息"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=758"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "758"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_GetOrder-获取报单的详细信息

### A_GetOrder-获取报单的详细信息

```cpp
Bool A_GetOrder(Integer orderId, OrderRef order)
```

**说明：**

> 获取报单的详细信息。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| orderId | Integer | 报单编号 |
| order  | OrderRef | 用于存放报单信息的变量 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 报单的详细信息 |

**示例：**

```cpp
Events
    OnReady()
    {
        Integer i;
        For i = 0 To A_AccountCount - 1
        {
            Range[0:DataCount - 1]
            {
                Print("accountId:" + A_AccountID(i) + ",symbol:" + Symbol);
                Array<Integer> orderIds;
                //获取指定合约未完成的报单数组
                Bool ret = A_GetUnFillOrderIDs(Symbol, orderIds, "", i);
                Integer j;
                For j = 0 To GetArraySize(orderIds) - 1
                {
                    Print("orderId:" + Text(orderIds[j]) + ",A_GetOrder:");
                    Order value;
                    //获取报单的详细信息
                    ret = A_GetOrder(orderIds[j], value);
                    Print(IIFString(ret, "True", "False") + "," + Text(value));
                }
            }
        }
    }
```
