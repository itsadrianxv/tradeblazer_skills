---
title: "ImpliedVolatility-获取股票期权的隐含波动率"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1099"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1099"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ImpliedVolatility-获取股票期权的隐含波动率

### ImpliedVolatility-获取股票期权的隐含波动率 

```cpp
Numeric ImpliedVolatility(Numeric DaysLeft,Numeric StrikePr,Numeric AssetPr,Numeric Rate100,Numeric MktVal,Integer PutCall,Integer EuroAmer01)
```

**说明：**

> 获取股票期权的隐含波动率。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| DaysLeft   | Numeric | 距离期权到期剩余的天数 |
| StrikePr   | Numeric | 期权的执行价格 |
| AssetPr    | Numeric | 期权标的的价格 |
| Rate100    | Numeric | 短期无风险利率，放大100倍，5%设置为5 |
| MktVal     | Numeric | 期权的市场价格 |
| PutCall    | Integer | <a href="/helper?product_id=999&search=期权的类型&type=search" target=_blank>期权的类型</a>，是看涨还是看跌期权 |
| EuroAmer01 | Integer | <a href="/helper?product_id=999&search=期权行权方式&type=search" target=_blank>期权行权方式</a>，是欧式还是美式期权 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 股票期权的隐含波动率 |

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
        Print("ImpliedVolatility:" + Text(ImpliedVolatility(TradingDayLeft, StrikePrice, data[id].Close, 5, Close, OptionType, OptionStyle)));
    }
```
