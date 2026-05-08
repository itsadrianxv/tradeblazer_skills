---
title: "A_GetFillCount-返回指定报单的成交笔数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=760"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "760"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_GetFillCount-返回指定报单的成交笔数

### A_GetFillCount-返回指定报单的成交笔数

```cpp
Integer A_GetFillCount(Integer orderId)
```

**说明：**

> 返回指定报单的成交笔数。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| orderId | Integer |  报单编号 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 指定报单的成交笔数 |

**示例：**

```cpp
Events
    OnReady()
    {
        Array<Integer> orderIds;
        //获取指定合约报单数组
        Bool ret = A_GetOrderIDs(Symbol, orderIds, "", 0);
        Integer j;
        For j = 0 To GetArraySize(orderIds) - 1
        {
            //返回指定报单的成交笔数
            Integer count = A_GetFillCount(orderIds[j]);
            Print("orderId:" + Text(orderIds[j]) + ",A_GetFillCount:" + Text(count));
        }
    }
```
