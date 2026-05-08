---
title: "A_BrokerID-返回当前策略应用的交易帐户对应的交易商ID"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=691"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "691"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_BrokerID-返回当前策略应用的交易帐户对应的交易商ID

### A_BrokerID-返回当前策略应用的交易帐户对应的交易商ID

```cpp
Integer A_BrokerID(Integer accountIndex = 0)
```

**说明：**

> 返回当前策略应用的交易帐户(头寸管理中绑定）对应的交易商ID，无效时返回无效值。<br>
> 这个交易商ID是经纪商内部ID，如需返回交易商名称，参考A_BrokerName函数。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| accountIndex | Integer | 账户下标索引 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 交易帐户对应的交易商ID |

**示例：**

```cpp
Events
    OnReady()
    {
        Integer i;
        For i = 0 To A_AccountCount - 1
        {
            //返回当前策略应用的交易帐户对应的交易商ID
            Integer brokerId = A_BrokerID(i);
            Print("accountIndex:" + Text(i) + ",A_BrokerID:" + Text(brokerId));
        }
    }
```
