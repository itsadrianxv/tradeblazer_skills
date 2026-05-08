---
title: "Account-账户资金"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1200"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1200"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Account-账户资金

| **属性**             | **类型** | **说明**                                 |
| -------------------- | -------- | ---------------------------------------- |
| **accountIndex**     | Integer  | 账户下标索引                             |
| **tradingDay**       | Numeric  | 交易日（YYYYMMDD.hhmmss）                |
| **available**        | Numeric  | 可用资金                                 |
| **withdrawQuota**    | Numeric  | 可取资金                                 |
| **frozenMargin**     | Numeric  | 冻结的保证金                             |
| **frozenCash**       | Numeric  | 冻结的资金                               |
| **currMargin**       | Numeric  | 占用保证金                               |
| **deliveryMargin**   | Numeric  | 交割保证金                               |
| **deposit**          | Numeric  | 入金金额                                 |
| **withdraw**         | Numeric  | 出金金额                                 |
| **commission**       | Numeric  | 手续费                                   |
| **frozenCommission** | Numeric  | 冻结的手续费                             |
| **closeProfit**      | Numeric  | 平仓盈亏（按结算价）                     |
| **positionProfit**   | Numeric  | 持仓盈亏（按结算价）                     |
| **closeProfitO**     | Numeric  | 平仓盈亏（按成本价）                     |
| **positionProfitO**  | Numeric  | 持仓盈亏（按成本价）                     |
| **positionProfitP**  | Numeric  | 参考盈亏(按盈亏成本价,股票有效)          |
| **balance**          | Numeric  | 期货结算准备金                           |
| **preBalance**       | Numeric  | 上次结算准备金                           |
| **otcMarketValue**   | Numeric  | OTC市值                                  |
| **cashMarketValue**  | Numeric  | 现金宝                                   |
| **buybackBalance**   | Numeric  | 回购金额                                 |
| **dynamicAmount**    | Numeric  | 动态权益                                 |
| **lastAmount**       | Numeric  | 最新权益                                 |
| **maintainAmount**   | Numeric  | 总市值（当前账户所有持仓的的净市值之和） |
| **netLever**         | Numeric  | 净杠杆                                   |
| **lever**            | Numeric  | 总杠杆                                   |
| **risk**             | Numeric  | 风险度（持仓保证金/动态权益）            |
| **flag**             | Integer  | [标识信息](#47.10 Enum_QuoteStatus-行情状态类型)（历史、实时） |
| **premium**             | Numeric  | 权利金            |  | Numeric  | 权利金            |
