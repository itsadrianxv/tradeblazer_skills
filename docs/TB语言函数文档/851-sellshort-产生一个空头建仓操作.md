---
title: "SellShort-产生一个空头建仓操作"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=851"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "851"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SellShort-产生一个空头建仓操作

### SellShort-产生一个空头建仓操作 

```cpp
Bool SellShort(Numeric Share=0,Numeric Price=0,Integer signalFlag=0)
```

**说明：**

> 产生一个空头建仓操作。<br>
> 该函数仅用于空头建仓，其处理规则如下：<br>
> 如果当前持仓状态为持平，即MarketPosition = 0 时，该函数按照参数进行空头建仓。<br>
> 如果当前持仓状态为多仓，即MarketPosition = 1 时，该函数平掉所有多仓，同时按照参数进行空头建仓，两个动作同时发出。<br>
> 如果当前持仓状态为空仓，即MarketPosition = -1 时，该函数将继续建仓，但具体是否能够成功建仓要取决于系统中关于连续建仓的设置，以及资金，最大持仓量等限制。<br>
> 当委托价格超出k线的有效范围，在历史数据上，将会取最接近的有效价格发单；在实盘中，将会按照实际委托价格发单。<br>
> 例如：当前k线有效价格为50-100，用SellShort(1,10)发单，委托价将以50发单。
> 
> 在MarketPosition=0或者MarketPosition=-1的情况下：（当前没有持仓或者持有空头持仓）<br>
> SellShort(50,10.2) 表示用10.2的价格空头卖出50张合约。<br>
> SellShort(10,Close) 表示用当前Bar收盘价空头卖出10张合约，马上发送委托。<br>
> SellShort(5,0) 表示用现价空头卖出5张合约，马上发送委托。<br>
> SellShort(0,0) 表示用现价按交易设置中设置的手数,马上发送委托。<br>
> 在MarketPosition=1的情况下：（当前持有多头持仓）<br>
> SellShort(10,Close) 表示平掉所有多头仓位，并用当前Bar收盘价空头卖出10张合约，马上发送委托。
> 
> 手数计算：<br>
> 每手合约市值 = 合约价格 * 合约单位 * 每点价值 = price * contractunit * bigpointvalue；<br>
> 每手合约保证金 = 保证金率(自行设定) * 每手合约市值；<br>
> 开仓手数 = 资金数量(自行设定或者用BAR数据策略函数)/每手合约保证金；<br>
> 开仓手数可以用round适当取整。


**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Share      | Numeric | 卖出数量，默认为使用系统设置参数 |
| Price      | Numeric | 卖出价格，默认=0时为使用现价(非最后Bar为Close) |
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
        SellShort(1, Open);
    }
```

<a href="/helper?product_id=999&search=[ 案例：交易函数 ]&type=search" target=_blank>[ 案例：交易函数 ]</a>
