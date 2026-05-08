---
title: "Sell-产生一个多头平仓操作"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=850"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "850"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Sell-产生一个多头平仓操作

### Sell-产生一个多头平仓操作 

```cpp
Bool Sell(Numeric Share=0,Numeric Price=0,Integer signalFlag=0)
```

**说明：**

> 产生一个多头平仓操作。<br>
> 该函数仅用于多头平仓，其处理规则如下：<br>
> 如果当前持仓状态为持平，即MarketPosition = 0 时，该函数不执行任何操作。<br>
> 如果当前持仓状态为空仓，即MarketPosition = -1 时，该函数不执行任何操作。<br>
> 如果当前持仓状态为多仓，即MarketPosition = 1 时，如果此时Share使用默认值，该函数将平掉所有多仓，达到持平的状态，否则只平掉参数Share的多仓。<br>
> 当委托价格超出k线的有效范围，在历史数据上，将会取最接近的有效价格发单；在实盘中，将会按照实际委托价格发单。<br>
> 例如：当前k线有效价格为50-100，用sell(1,10)发单，委托价将以50发单。
> 
> 在MarketPosition==1的情况下：<br>
> Sell(50,10.2) 表示用10.2的价格卖出50张合约。<br>
> Sell(10,Close) 表示用当前Bar收盘价卖出10张合约，马上发送委托。<br>
> Sell(5,0) 表示用现价卖出5张合约，马上发送委托。<br>
> Sell(0,0) 表示用现价按交易设置中的设置,马上发送委托。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Share      | Numeric | 卖出数量，默认为平掉当前所有持仓 |
| Price      | Numeric | 卖出价格，默认为0时为使用现价(非最后Bar为Close) |
| signalFlag | Integer | <a href="/helper?product_id=999&search=信号标识&type=search" target=_blank>信号标识</a>，默认为0，0表示矫正价格，Enum_Signal_UnCorrectPrice表示不矫正价格，Enum_Signal_NotSend()表示信号不委托 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 执行成功返回True，否则返回False |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Buy(1, Open);
        Sell(1, Close);
    }
```

<a href="/helper?product_id=999&search=[ 案例：交易函数 ]&type=search" target=_blank>[ 案例：交易函数 ]</a>
