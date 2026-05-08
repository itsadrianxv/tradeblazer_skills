---
title: "A_AccountIndex-获取账户下标索引"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=686"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "686"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_AccountIndex-获取账户下标索引

### A_AccountIndex-获取账户下标索引

```cpp
Integer A_AccountIndex(String accountId, Integer brorkerId = 0)
```

**说明：**

> 获取账户下标索引。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| accountId | String | 账号ID |
| brorkerId | Integer | 期货公司brokerID，默认为0，表示不考虑期货公司brokerID，取第一个匹配的账号的下标索引 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 账户下标索引 |

**示例：**

```cpp
Events
    OnReady()
    {
        Integer accountIndex = A_AccountIndex("rivtest008", 1);//账户索引
        Print("A_AccountIndex:" + Text(accountIndex));
    }
```
