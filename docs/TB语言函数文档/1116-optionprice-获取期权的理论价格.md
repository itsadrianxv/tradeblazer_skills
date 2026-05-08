---
title: "OptionPrice-获取期权的理论价格"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1116"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1116"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# OptionPrice-获取期权的理论价格

### OptionPrice-获取期权的理论价格 

```cpp
Numeric OptionPrice(Numeric MyAssetType,Numeric DaysLeft,Numeric StrikePr,Numeric AssetPr,Numeric Rate100,Numeric Yield100,Numeric ForeignRate100,Numeric Volty100,Integer PutCall,Integer EuroAmer01)
```

**说明：**

> 获取期权的理论价格。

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

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 期权的理论价格 |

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
        Print("OptionPrice:" + Text(OptionPrice(1, TradingDayLeft, StrikePrice, data[id].Close, 5, 0, 0, volty, OptionType, OptionStyle)));
    }
```
