---
title: "A_GetOrderIDs-获取报单数组"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=744"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "744"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_GetOrderIDs-获取报单数组

### A_GetOrderIDs-获取报单数组 

```cpp
Bool A_GetOrderIDs(ArrayRef<Integer> orderId, String createSource= "", Integer accountIndex = 0)
```

**说明：**

> 获取合约报单数组。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| orderId      | ArrayRef&lt;Integer&gt; | 委托单号 |
| createSource | String  | 操作源，默认为空，即所有操作源 |
| accountIndex | Integer | 账户下标索引 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 报单数组 |

**示例：**

```cpp
Events
    OnReady()
    {
        Integer i;
        For i = 0 To A_AccountCount - 1
        {
            Print(A_AccountID(i) + ",A_GetOrderIDs:");
            Array<Integer> ids;
            //获取报单数组
            Bool ret = A_GetOrderIDs(ids, "", i);
            Print(IIFString(ret, "True", "False") + "," + TextArray(ids));
        }
    }
```
