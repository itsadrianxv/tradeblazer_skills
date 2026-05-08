---
title: "A_GetPosition-获取指定合约的仓位"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=712"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "712"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_GetPosition-获取指定合约的仓位

### A_GetPosition-获取指定合约的仓位

```cpp
Bool A_GetPosition(String symbol, PositionRef pos, String createSource = "", Integer accountIndex = 0)
```

**说明：**

> 如果指定了操作源，获取该操作源下当日的委托仓（没有昨仓）。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbol | String | 合约代码 |
| pos    | PositionRef | 用于存放仓位数据的变量 |
| createSource | String | 操作源，默认为空，即所有操作源 |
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
            Range[0:DataCount - 1]
            {
                Position pos;
                //获取指定合约当前仓位
                Bool ret = A_GetPosition(Symbol, pos, "", i);
                Print("A_GetPosition:" + IIFString(ret, "True", "False") + "," + Text(pos));
            }
        }
    }
```
