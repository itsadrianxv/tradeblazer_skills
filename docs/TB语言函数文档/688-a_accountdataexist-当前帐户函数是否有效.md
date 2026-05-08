---
title: "A_AccountDataExist-当前帐户函数是否有效"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=688"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "688"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_AccountDataExist-当前帐户函数是否有效

### A_AccountDataExist-当前帐户函数是否有效

```cpp
Bool A_AccountDataExist(Integer accountIndex = 0)
```

**说明：**

> 当前策略应用商品的帐户数据是否有效。如果数据已经准备好，返回True，则返回False。<br>
> 该函数是否有效取决于是否在超级图表的公式应用设置中选择好要进行交易的帐户。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| accountIndex | Integer | 账户下标索引 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 帐户数据是否有效 |

**示例：**

```cpp
Events
    OnReady()
    {
        Integer i;
        For i = 0 To A_AccountCount() - 1
        {
            Bool ret = A_AccountDataExist(i);//当前策略应用商品的帐户数据是否有效
            Print("A_AccountDataExist:" + IIFString(ret, "True", "False"));
        }
    }
```
