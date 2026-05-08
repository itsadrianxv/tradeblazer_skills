---
title: "BlackScholes-获取股票期权的理论价格"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1115"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1115"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# BlackScholes-获取股票期权的理论价格

### BlackScholes-获取股票期权的理论价格 

```cpp
Numeric BlackScholes(Numeric DaysLeft,Numeric StrikePr,Numeric AssetPr,Numeric Rate100,Numeric Volty100,Integer PutCall,Integer EuroAmer01)
```

**说明：**

> 获取股票期权的理论价格。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| DaysLeft   | Numeric | 距离期权到期剩余的天数 |
| StrikePr   | Numeric | 期权的执行价格 |
| AssetPr    | Numeric | 期权标的的价格 |
| Rate100    | Numeric | 短期无风险利率，放大100倍，5%设置为5 |
| Volty100   | Numeric | 期权标的的波动率，放大100倍，20%设置为20 |
| PutCall    | Integer | <a href="/helper?product_id=999&search=期权的类型&type=search" target=_blank>期权的类型</a>，是看涨还是看跌期权 |
| EuroAmer01 | Integer | <a href="/helper?product_id=999&search=期权行权方式&type=search" target=_blank>期权行权方式</a>，是欧式还是美式期权 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 股票期权的理论价格 |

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
        Print("BlackScholes:" + Text(BlackScholes(TradingDayLeft, StrikePrice, data[id].Close, 5, volty, OptionType, OptionStyle)));
    }
```
