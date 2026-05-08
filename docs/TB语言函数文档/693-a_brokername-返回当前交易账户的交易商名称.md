---
title: "A_BrokerName-返回当前交易账户的交易商名称"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=693"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "693"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_BrokerName-返回当前交易账户的交易商名称

### A_BrokerName-返回当前交易账户的交易商名称

```cpp
String A_BrokerName(Integer accountIndex = 0)
```

**说明：**

> 返回当前交易帐户对应的交易商名称。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| accountIndex | Integer | 账户下标索引 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 当前交易帐户对应的交易商名称，无效时返回空串 |

**示例：**

```cpp
Events
    OnReady()
    {
        Integer i;
        For i = 0 To A_AccountCount - 1
        {
            String brokerName = A_BrokerName(i);//返回当前交易账户的交易商名称
            Print("accountIndex:" + Text(i) + "A_BrokerName:" + brokerName);
        }
    }
```
