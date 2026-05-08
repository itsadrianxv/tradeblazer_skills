---
title: "A_BuyToCover-指定账户指定合约平空头单"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=775"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "775"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_BuyToCover-指定账户指定合约平空头单

### A_BuyToCover-指定账户指定合约平空头单

```cpp
Bool A_BuyToCover(String symbol, Numeric lot, Numeric price, ArrayRef<Integer> orderIds, String userNote = "", String createSource = "", Integer accountIndex = 0)
```

**说明：**

> 指定账户指定合约平空头单。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbol | String  | 合约代码 |
| lot    | Numeric | 手数 |
| price  | Numeric | 价格 |
| orderIds | ArrayRef&lt;Integer&gt; | 报单索引 |
| userNote | String | 用户注释 |
| createSource | String | 操作源 |
| accountIndex | Integer | 账户下标索引 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示发单成功，False表示发单失败 |

**示例：**

```cpp
Vars
    Global Integer sendCount(0);
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        if(BarStatus == 2 && sendCount == 0)
        {//发开仓单
            Array<Integer> orders;
            //指定账户指定合约开多头单
            Bool ret = A_BuyToCover(Symbol, 1, Q_AskPrice, orders, "", "");
            Print("A_BuyToCover:" + IIFString(ret, "True", "False") + "," + TextArray(orders));
            if(ret)
            {
                sendCount = sendCount + 1;
            }
        }
    }
```
