---
title: "A_BrokerIDs-返回当前策略应用的所有交易账户的交易商ID"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=692"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "692"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_BrokerIDs-返回当前策略应用的所有交易账户的交易商ID

### A_BrokerIDs-返回当前策略应用的所有交易账户的交易商ID

```cpp
Bool A_BrokerIDs(ArrayRef<Integer> brokerID)
```

**说明：**

> 返回当前策略应用的所有交易账户的交易商ID。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| brokerID | ArrayRef&lt;Integer&gt; | 交易商ID数组对象 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示成功，False表示失败 |

**示例：**

```cpp
Events
    OnReady()
    {
        Array<Integer> brokerIds;
        Bool ret = A_BrokerIDs(brokerIds);//返回当前策略应用的所有交易账户ID
        Print("A_BrokerIDs:" + IIFString(ret, "True", "False") + "," + TextArray(brokerIds));
    }
```
