---
title: "A_GetUnFillOrderIDs-获取指定合约未完成的报单数组"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=730"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "730"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_GetUnFillOrderIDs-获取指定合约未完成的报单数组

### A_GetUnFillOrderIDs-获取指定合约未完成的报单数组

```cpp
Bool A_GetUnFillOrderIDs(String symbol, ArrayRef<Integer> orderId, String filterByCreateSource,Integer accountIndex = 0)
```

**说明：**

> 获取指定合约未完成的报单数组。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbol | String | 合约代码 |
| orderId | ArrayRef&lt;Integer&gt; | 存放报单号的数组 |
| createSource | String | 操作源，默认为空，即所有操作源 |
| accountIndex | Integer | 账户下标索引，默认是当前账号  |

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
                Print(A_AccountID(i) + "," + Symbol + ",A_GetUnFillOrderIDs:");
                Array<Integer> ids;
                //获取指定合约未完成的报单数组
                Bool ret = A_GetUnFillOrderIDs(Symbol, ids, "", i);
                Print(IIFString(ret, "True", "False") + "," + TextArray(ids));
            }
        }
    }
```
