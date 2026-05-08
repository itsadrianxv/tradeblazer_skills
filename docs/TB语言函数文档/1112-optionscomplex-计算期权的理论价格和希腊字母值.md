---
title: "OptionsComplex-计算期权的理论价格和希腊字母值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1112"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1112"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# OptionsComplex-计算期权的理论价格和希腊字母值

### OptionsComplex-计算期权的理论价格和希腊字母值 

```cpp
Numeric OptionsComplex(Numeric MyAssetType,Numeric DaysLeft,Numeric StrikePr,Numeric AssetPr,Numeric Rate100,Numeric Yield100,Numeric ForeignRate100,Numeric Volty100,Integer PutCall,Integer EuroAmer01,NumericRef oOptPrice,NumericRef oDelta,NumericRef oGamma,NumericRef oVega,NumericRef oTheta,NumericRef oRho)
```

**说明：**

> 计算期权的理论价格和希腊字母值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| MyAssetType | Numeric | 期权标的的类型：1 - 无分红的股票；2 - 有分红的股票；3 - 期货；4 - 外汇； |
| DaysLeft   | Numeric | 距离期权到期剩余的天数 |
| StrikePr   | Numeric | 期权的执行价格 |
| AssetPr    | Numeric | 期权标的的价格 |
| Rate100    | Numeric | 短期无风险利率，放大100倍，5%设置为5 |
| Yield100   | Numeric | 分红的收益率，放大100倍，2%设置为2 |
| ForeignRate100 | Numeric | 外币的短期无风险利率，放大100倍，3%设置为3 |
| Volty100   | Numeric | 期权标的的波动率，放大100倍，20%设置为20 |
| PutCall    | Integer | <a href="/helper?product_id=999&search=期权的类型&type=search" target=_blank>期权的类型</a>，是看涨还是看跌期权 |
| EuroAmer01 | Integer | <a href="/helper?product_id=999&search=期权行权方式&type=search" target=_blank>期权行权方式</a>，是欧式还是美式期权 |
| oOptPrice | NumericRef | 引用参数，返回期权的理论价格 |
| oDelta | NumericRef | 引用参数，返回期权的Delta值 |
| oGamma | NumericRef | 引用参数，返回期权的Gamma值 |
| oVega  | NumericRef | 引用参数，返回期权的Vega值 |
| oTheta | NumericRef | 引用参数，返回期权的Theta值 |
| oRho | NumericRef | 引用参数，返回期权的Rho值 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 为1时表示计算有效，-1时表示计算无效 |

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
        Numeric oOptPrice(0);
        Numeric oDelta(0);
        Numeric oGamma(0);
        Numeric oVega(0);
        Numeric oTheta(0);
        Numeric oRho(0);
        Numeric ret = OptionsComplex(1, TradingDayLeft, StrikePrice, data[id].Close, 5, 0, 0, volty, OptionType, OptionStyle, oOptPrice, oDelta, oGamma, oVega, oTheta, oRho);
        Print("OptionsComplex:" + Text(ret) + ",oOptPrice:" + Text(oOptPrice) + ",oDelta:" + Text(oDelta) + ",oGamma:" + Text(oGamma) + ",oVega:" + Text(oVega) + ",oTheta:" + Text(oTheta) + ",oRho:" + Text(oRho));
    }
```
