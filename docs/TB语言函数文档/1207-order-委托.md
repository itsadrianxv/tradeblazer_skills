---
title: "Order-委托"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1207"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1207"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Order-委托

### Order-委托

| 属性               | 类型    | 说明                                                         |
| ------------------ | ------- | ------------------------------------------------------------ |
| **brokerId**       | Integer | 经济公司ID                                                   |
| **accountId**      | String  | 资金账户ID                                                   |
| **accountIndex**   | Integer | 账户下标索引                                                 |
| **tradingDay**     | Numeric | 交易日（YYYYMMDD.hhmmss）                                    |
| **symbol**         | String  | 合约代码                                                     |
| **orderId**        | Integer | 报单索引                                                     |
| **userNote**       | String  | 用户注释                                                     |
| **exchOrderId**    | String  | 报单编号（交易所）                                           |
| **localDateTime**  | Numeric | 报单委托时间（本地）                                         |
| **createDateTime** | Numeric | 报单委托时间（交易所）                                       |
| **cancelDateTime** | Numeric | 撤单委托时间（交易所）                                       |
| **volume**         | Integer | 委托量                                                       |
| **price**          | Numeric | 委托价                                                       |
| **theoryPrice**    | Numeric | 理论价                                                       |
| **fillVolume**     | Numeric | 成交量                                                       |
| **fillAmount**     | Numeric | 成交金额                                                     |
| **side**           | Integer | <a href="/helper?product_id=999&search=买卖方向&type=search" target=_blank>买卖方向</a>，如：Enum_Buy、Enum_Sell               |
| **combOffset**     | Integer | <a href="/helper?product_id=999&search=开平标志&type=search" target=_blank>开平标志</a>，如：Enum_Entry、Enum_Exit、Enum_ExitToday |
| **priceType**      | Integer | <a href="/helper?product_id=999&search=价格类型&type=search" target=_blank>价格类型</a>，如：Enum_PriceType_Limit、Enum_PriceType_Market、Enum_PriceType_OwnBest、Enum_PriceType_OpponentBest、Enum_PriceType_BestToCancel、Enum_PriceType_BestToLimit、Enum_PriceType_TotalFilledOrCancel、Enum_PriceType_FixPrice |
| **hedge**          | Integer | <a href="/helper?product_id=999&search=投机套保&type=search" target=_blank>投机套保</a>，如：Enum_HedgeType_Speculatio、Enum_HedgeType_Arbitrage、Enum_HedgeType_Hedge、Enum_HedgeType_MarketMaker |
| **status**         | Integer | <a href="/helper?product_id=999&search=报单状态&type=search" target=_blank>报单状态</a>，如：Enum_Declare、Enum_Declared、Enum_FillPart、Enum_Filled、Enum_Canceling、Enum_Canceled、Enum_Deleted |
| **createId**       | Integer | <a href="/helper?product_id=999&search=报单源ID&type=search" target=_blank>报单源ID</a>，如：Enum_Trade_Source_Extra、Enum_Trade_Source_Manual、Enum_Trade_Source_Program、Enum_Trade_Source_TBPY、Enum_Trade_Source_Algo、Enum_Trade_Source_Helper、Enum_Trade_Source_Monitor、Enum_Trade_Source_ALL |
| **createSource**   | String  | 报单源                                                       |
| **cancelSource**   | String  | 撤单源                                                       |
| **note**           | String  | 详细信息                                                     |
| **commission**     | Numeric | 手续费                                                       |
| **flag**           | Integer | <a href="/helper?product_id=999&search=标识信息&type=search" target=_blank>标识信息</a>（历史、实时）                |
