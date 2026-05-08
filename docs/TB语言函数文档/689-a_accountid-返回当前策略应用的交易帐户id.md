---
title: "A_AccountID-返回当前策略应用的交易帐户ID"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=689"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "689"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_AccountID-返回当前策略应用的交易帐户ID

### A_AccountID-返回当前策略应用的交易帐户ID

```cpp
String A_AccountID(Integer accountIndex = 0)
```

**说明：**

> 返回当前策略应用的交易帐户ID。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| accountIndex | Integer | 账户下标索引 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 交易帐户ID，无效时返回空串 |

**示例：**

```cpp
Events
    OnReady()
    {
        Integer i;
        For i = 0 To A_AccountCount - 1
        {
            String accountName = A_AccountID(i);//返回当前策略应用的交易帐户ID
            Print("accountIndex:" + Text(i) + ",A_AccountID:" + accountName);
        }
    }
```
