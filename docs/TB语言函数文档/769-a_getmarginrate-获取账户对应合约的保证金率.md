---
title: "A_GetMarginRate-获取账户对应合约的保证金率"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=769"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "769"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_GetMarginRate-获取账户对应合约的保证金率

### A_GetMarginRate-获取账户对应合约的保证金率

```cpp
Bool A_GetMarginRate(String symbol, MarginRateRef rate, Integer accountIndex = 0)
```

**说明：**

> 获取账户对应合约的保证金率。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbol | String | 合约代码 |
| rate   | MarginRateRef | 保证金率 |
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
        MarginRate mRate;
        //获取账户对应合约的保证金率
        Bool ret = A_GetMarginRate(Symbol, mRate);
        Print("A_GetMarginRate:" + IIFString(ret, "True", "False") + "," + Text(mRate));
    }
```
