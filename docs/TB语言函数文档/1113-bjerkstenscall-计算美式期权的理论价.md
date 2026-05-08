---
title: "BjerkStensCall-计算美式期权的理论价"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1113"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1113"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# BjerkStensCall-计算美式期权的理论价

### BjerkStensCall-计算美式期权的理论价 

```cpp
Numeric BjerkStensCall(Numeric AssetPr,Numeric StrikePr,Numeric YearsLeft,Numeric InterestRate,Numeric Carry,Numeric Volty)
```

**说明：**

> 计算美式看涨期权的理论价格;<br>
> 也可以通过参数转换来计算美式看跌期权的理论价格，计算看涨期权时，传入参数依次为(AssetPr,StrikePr,YearsLeft,InterestRate,Carry,Volty)<br>
> 用于计算看跌期权是，传入参数需要修改为(StrikePr,AssetPr,YearsLeft,InterestRate-Carry,-Carry,volty)<br>
> Carry的输入取决于期权标的资产的类型：<br>
> 1、无分红的股票 - 设置为年无风险利率；<br>
> 2、有分红的股票 - 设置为年无风险利率减去年分红收益；<br>
> 3、期货合约 - 设置为0；<br>
> 4、外汇货币 - 设置为本币无风险利率减去外币无风险利率。<br>
> 计算公式的原理参照Bjerksund & Stensland模型。需要获取更多信息，请参加以下内容：<br>
> Chriss, Neil A. Black-Scholes and Beyond: Option Pricing Models. McGraw-Hill, 1997.<br>
> Haug, Espen Gaarder. Option Pricing Formulas. McGraw-Hill, 1998.

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| AssetPr | Numeric | 期权的标的价格 |
| StrikePr | Numeric | 期权的执行价格 |
| YearsLeft | Numeric | 期权距离到期剩余的时间，以年为单位，按1年365天转换 |
| InterestRate | Numeric | 短期无风险利率值，5%设置为0.005 |
| Carry   | Numeric | 持有成本，通常为短期无风险利率值，5%设置为0.005 |
| Volty   | Numeric | 期权标的的波动率，20%设置为0.2 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 美式期权的理论价 |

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
        Print("BjerkStensCall:" + Text(BjerkStensCall(data[id].Close, StrikePrice, TradingDayLeft / 365.0, 5, 2, volty)));
    }
```
