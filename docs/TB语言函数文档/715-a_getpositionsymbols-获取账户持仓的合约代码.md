---
title: "A_GetPositionSymbols-获取账户持仓的合约代码"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=715"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "715"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_GetPositionSymbols-获取账户持仓的合约代码

### A_GetPositionSymbols-获取账户持仓的合约代码

```cpp
Bool A_GetPositionSymbols(ArrayRef<String> symbol, Integer accountIndex = 0)
```

**说明：**

> 获取账户持仓的合约代码。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbol | ArrayRef&lt;String&gt; | 合约代码 |
| accountIndex | Integer | 账户下标索引 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示获取成功，False表示获取失败 |

**示例：**

```cpp
Events
    OnReady()
    {
        Integer i;
        For i = 0 To A_AccountCount - 1
        {
            Print("AccountId:" + A_AccountID(i));
            Array<String> symbols;
            //获取账户持仓的合约代码 
            Bool ret = A_GetPositionSymbols(symbols, i);
            Print("A_GetPositionSymbols:" + IIFString(ret, "True", "False") + "," + TextArray(symbols));
            Integer j;
            For j = 0 To GetArraySize(symbols) - 1
            {
                Position pos;
                //获取指定合约当前仓位
                Bool ret = A_GetPosition(symbols[j], pos, "", i);
                Print("A_GetPosition:" + IIFString(ret, "True", "False") + "," + Text(pos));
            }
        }
    }
```
