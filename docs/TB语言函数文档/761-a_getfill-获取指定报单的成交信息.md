---
title: "A_GetFill-获取指定报单的成交信息"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=761"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "761"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_GetFill-获取指定报单的成交信息

### A_GetFill-获取指定报单的成交信息

```cpp
Bool A_GetFill(Integer orderId, Integer seq, FillRef fill)
```

**说明：**

> 获取指定报单的成交信息。一次报单可能多次成交, seq表示第几次成交的序号。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| orderId | Integer | 报单编号 |
| seq     | Integer | 成交序号 |
| fill    | FillRef | 存放成交信息 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示获取成功，False表示获取失败 |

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
                Print("accountIndex:" + A_AccountID(i) + ",symbol:" + Symbol);
                Array<Integer> orderIds;
                //获取指定合约报单数组
                Bool ret = A_GetOrderIDs(Symbol, orderIds, "", i);
                Integer j;
                For j = 0 To GetArraySize(orderIds) - 1
                {
                    //返回指定报单的成交笔数
                    Integer count = A_GetFillCount(orderIds[j]);
                    Print("orderId:" + Text(orderIds[j]) + ",A_GetFillCount:" + Text(count));
                    Integer k;
                    For k = 0 To count - 1
                    {
                        Print("FillSeq:" + Text(k) + ",A_GetFill:");
                        Fill fillValue;
                        //获取指定报单的成交信息
                        ret = A_GetFill(orderIds[j], k, fillValue);
                        Print(IIFString(ret, "True", "False") + "," + Text(fillValue));
                    }
                }
            }
        }
    }
```
