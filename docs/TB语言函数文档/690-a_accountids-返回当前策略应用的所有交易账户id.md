---
title: "A_AccountIDs-返回当前策略应用的所有交易账户ID"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=690"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "690"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_AccountIDs-返回当前策略应用的所有交易账户ID

### A_AccountIDs-返回当前策略应用的所有交易账户ID

```cpp
Bool A_AccountIDs(ArrayRef<String> accountId)
```

**说明：**

> 返回当前策略应用的所有交易账户ID。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| accountId | ArrayRef&lt;String&gt; | 所有交易账户ID |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示成功，False表示失败 |

**示例：**

```cpp
Events
    OnReady()
    {
        Array<String> accountIds;
        Bool ret = A_AccountIDs(accountIds);//返回当前策略应用的所有交易账户ID
        Print("A_AccountIDs:" + IIFString(ret, "True", "False") + "," + TextArray(accountIds));
    }
```
