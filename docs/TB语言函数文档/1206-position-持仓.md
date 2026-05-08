---
title: "Position-持仓"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1206"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1206"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Position-持仓

### Position-持仓

| 属性                                | 类型    | 说明                                        |
| ----------------------------------- | ------- | ------------------------------------------- |
| **brokerId**                        | Integer | 经济公司ID                                  |
| **accountId**                       | String  | 资金账户ID                                  |
| **accountIndex**                    | Integer | 账户下标索引                                |
| **tradingDay**                      | Numeric | 交易日（YYYYMMDD.hhmmss）                   |
| **symbol**                          | String  | 合约代码                                    |
| **longCurrentVolume**               | Integer | 多头当前持仓                                |
| **longYesterdayVolume**             | Integer | 多头剩余昨仓                                |
| **longPreYesterdayVolume**          | Integer | 多头期初持仓                                |
| **longActiveVolume**                | Integer | 多头未成交的报单净委托量                    |
| **longActiveCloseVolume**           | Integer | 多头未成交的报单平仓委托量                  |
| **longActiveCloseYesterdayVolume**  | Integer | 多头未成交的报单平昨委托量                  |
| **longCloseVolume**                 | Integer | 多头当前平仓量                              |
| **longCanSellVolume**               | Integer | 多头可平量                                  |
| **longCanSellYesterdayVolume**      | Integer | 多头昨仓可平量                              |
| **longMarketValue**                 | Numeric | 多头持仓市值                                |
| **longAvgPrice**                    | Numeric | 多头均价（买均价，按结算价）                |
| **longFloatProfit**                 | Numeric | 多头浮动盈亏（买盈亏，按结算价）            |
| **longAvgPriceO**                   | Numeric | 多头均价【买均价，按成本价(只支持ctp)】     |
| **longFloatProfitO**                | Numeric | 多头浮动盈亏【买盈亏，按成本价(只支持ctp)】 |
| **longUseMarginAmount**             | Numeric | 多头占用的保证金                            |
| **shortCurrentVolume**              | Integer | 空头当前持仓                                |
| **shortYesterdayVolume**            | Integer | 空头剩余昨仓                                |
| **shortPreYesterdayVolume**         | Integer | 空头期初持仓                                |
| **shortActiveVolume**               | Integer | 空头未成交的报单净委托量                    |
| **shortActiveCloseVolume**          | Integer | 空头未成交的报单平仓委托量                  |
| **shortActiveCloseYesterdayVolume** | Integer | 空头未成交的报单平昨委托量                  |
| **shortCloseVolume**                | Integer | 空头当前平仓量                              |
| **shortCanCoverVolume**             | Integer | 空头可平量                                  |
| **shortCanCoverYesterdayVolume**    | Integer | 空头昨仓可平量                              |
| **shortMarketValue**                | Numeric | 空头持仓市值                                |
| **shortAvgPrice**                   | Numeric | 空头均价（买均价，按结算价）                |
| **shortFloatProfit**                | Numeric | 空头浮动盈亏（买盈亏，按结算价）            |
| **shortAvgPriceO**                  | Numeric | 空头均价【买均价，按成本价(只支持ctp)】     |
| **shortFloatProfitO**               | Numeric | 空头浮动盈亏【买盈亏，按成本价(只支持ctp)】 |
| **shortUseMarginAmount**            | Numeric | 空头占用的保证金                            |
| **cancelTimes**                     | Integer | 合约的撤单次数                              |
| **longOpenTotalAmount**             | Numeric | 多头开仓累计金额                            |
| **longCloseTotalAmount**            | Numeric | 多头平仓累计金额                            |
| **shortOpenTotalAmount**            | Numeric | 空头开仓累计金额                            |
| **shortCloseTotalAmount**           | Numeric | 空头平仓累计金额                            |
| **avgPriceP**                       | Numeric | 盈亏成本价(股票有效)                                      |
| **floatProfitP**                    | Numeric | 参考盈亏(按盈亏成本价,股票有效)             |
| **commission**                      | Numeric | 手续费                                      |
| **flag**                            | Integer | <a href="/helper?product_id=999&search=标识信息&type=search" target=_blank>标识信息</a>（历史、实时） |
