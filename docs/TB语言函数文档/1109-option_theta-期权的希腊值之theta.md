---
title: "Option_Theta-期权的希腊值之THETA"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1109"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1109"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Option_Theta-期权的希腊值之THETA

### Option_Theta-期权的希腊值之THETA 

```cpp
Numeric Option_Theta(Numeric s0, Numeric k, Numeric tbtdays, Numeric tbr, Numeric tbv100, Numeric dv, Numeric flag, Numeric baryear)
```

**说明：**

> 期权的希腊值之THETA。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| s0     | Numeric | 标的物价格 |
| k      | Numeric | 行权价 |
| tbtdays | Numeric | 期权到期时间 |
| tbr    | Numeric | 无风险利率 |
| tbv100 | Numeric | 期权波动率 |
| dv     | Numeric | 期权标的分红率 |
| flag   | Numeric | <a href="/helper?product_id=999&search=期权的类型&type=search" target=_blank>期权的类型</a>，是看涨还是看跌期权 |
| baryear | Numeric | 一年多少Bar |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 期权的Theta值 |

**示例：**

```cpp
Vars
    Global Integer id(0);
    Global Bool subFlag(False);

Events
    OnReady()
    {
        if(!subFlag)
        {
            id = SubscribeBar(RelativeSymbol, "1d", BeginDateTime);
            subFlag = True;
        }
    }

    OnBar(ArrayRef<Integer> indexs)
    {
        Numeric volty = Volatility(data[id].Close);
        Print("Option_Theta:" + Text(Option_Theta(data[id].Close, StrikePrice, TradingDayLeft, 5, volty, 10, OptionType, 240)));
    }
```
