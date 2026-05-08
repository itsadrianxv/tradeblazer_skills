---
title: "A_LastEquity-返回指定交易帐户的最新权益"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=2928"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "2928"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_LastEquity-返回指定交易帐户的最新权益

```
Numeric A_LastEquity(Integer accountIndex = 0)
```

**说明：**

> 返回当前策略应用的交易帐户的最新权益。<br>
> 注：不能使用于历史测试，仅适用于实时行情交易。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| accountIndex | Integer | 账户下标索引 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 最新权益 |

**示例：**

```
Events
    OnReady()
    {
        Integer i;
        For i = 0 To A_AccountCount - 1
        {
            String id = A_AccountID(i);
            Numeric value = A_LastEquity(i);
            Print("accountId:" + id + ",A_LastEquity:" + Text(A_LastEquity));
        }
    }
```
