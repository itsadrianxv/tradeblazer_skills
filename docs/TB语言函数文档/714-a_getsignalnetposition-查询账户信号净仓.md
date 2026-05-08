---
title: "A_GetSignalNetPosition-查询账户信号净仓"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=714"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "714"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_GetSignalNetPosition-查询账户信号净仓

### A_GetSignalNetPosition-查询账户信号净仓  

```cpp
void A_GetSignalNetPosition(ArrayRef<String> accountIds, ArrayRef<String> symbols, ArrayRef<Integer> yesterdays, ArrayRef<Integer> currents)
```

**说明：**

> 查询账户信号净仓。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| accountIds | ArrayRef&lt;String&gt; | 账户ID集合 |
| symbols | ArrayRef&lt;String&gt; | 合约代码集合 |
| yesterdays | ArrayRef&lt;Integer&gt; | 昨日信号净仓集合 |
| currents | ArrayRef&lt;Integer&gt; | 当前信号净仓集合 |

**返回值：**无

**示例：**

```cpp
Events
    OnReady()
    {
        Array<String> symbols;
        Array<String> accountIds;
        Array<Integer> yesterdays;
        Array<Integer> currents;
        //查询账户信号净仓
        A_GetSignalNetPosition(accountIds, symbols, yesterdays, currents);
        Print("A_GetSignalNetPosition:" + TextArray(accountIds) + "," + TextArray(symbols) + "," + TextArray(yesterdays) + "," + TextArray(currents));
    }
```

<a href="/helper?product_id=999&search=[ 案例：设置账户未发送的净委托量 ]&type=search" target=_blank>[ 案例：设置账户未发送的净委托量 ]</a>
