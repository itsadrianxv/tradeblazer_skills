---
title: "A_GetCommissionRate-获取账户对应合约的手续费率"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=768"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "768"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_GetCommissionRate-获取账户对应合约的手续费率

### A_GetCommissionRate-获取账户对应合约的手续费率

```cpp
Bool A_GetCommissionRate(String symbol, CommissionRateRef rate, Integer accountIndex = 0)
```

**说明：**

> 获取账户对应合约的手续费率。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbol | String | 合约代码 |
| rate   | CommissionRateRef | 手续费率 |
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
        CommissionRate cRate;
        //获取账户对应合约的手续费率
        Bool ret = A_GetCommissionRate(Symbol, cRate);
        Print("A_GetCommissionRate:" + IIFString(ret, "True", "False") + "," + Text(cRate));
    }
```
