---
title: "CodeProperty-合约属性"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1196"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1196"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# CodeProperty-合约属性

### 49.1 CodeProperty-合约属性

| **属性**              | **类型** | **说明**                                                     |
| --------------------- | -------- | ------------------------------------------------------------ |
| **symbol**            | String   | 合约代码                                                     |
| **bigCategory**       | Integer  | [商品大类](#47.6 Enum_Category-商品大类)，如：Enum_CategoryStocks、Enum_CategoryFutures、Enum_CategoryForexs、Enum_CategoryBonds、Enum_CategoryFunds、Enum_CategoryOptions、Enum_CategorySpotTrans、Enum_CategoryForeignFutures、Enum_CategoryForeignStocks |
| **symbolName**        | String   | 商品名称                                                     |
| **symbolType**        | String   | 品种名                                                       |
| **dealTimes**         | String   | 交易时段，格式为： 09:00-10:15;10:30-11:30;13:30-14:15;14:30-15:00; |
| **decDigits**         | Integer  | 小数点位数                                                   |
| **priceScale**        | Numeric  | 最小变动加价(1/100,1/1000)                                   |
| **minMove**           | Integer  | 变动最小单位(1,20,50) 最小价格变动 = fPriceScale * nMinMove;默认为1 |
| **contractUnit**      | Integer  | 合约单位 期货中1张合约包含N吨铜，小麦等                      |
| **marginMode**        | Integer  | 保证金计算方式                                               |
| **baseShares**        | Integer  | 最小委托量                                                   |
| **handShares**        | Integer  | 一手量                                                       |
| **incrementalShares** | Integer  | 最小交易增量                                                 |
| **currencyID**        | Integer  | [币种](#47.7 Enum_CO_Currency-币种标志)，如：Enum_CORMB、Enum_COUSA、Enum_COHK、Enum_COGBP、Enum_COJPY、Enum_COCAD、Enum_COAUD、Enum_COEUR、Enum_COCHF、Enum_COKOR |
| **bigPointValue**     | Numeric  | 每个整数点的价值                                             |
| **effectiveDateTime** | Numeric  | 生效时间                                                     |
| **expiredDateTime**   | Numeric  | 到期时间                                                     |
| **openDateTime**      | Numeric  | 上市时间                                                     |
| **timeZone**          | Integer  | [所在时区枚举](#47.8 Enum_TimeZone-时区标志)，如：Enum_TimeZone_Hong_Kong、Enum_TimeZone_Kuala_Lumpur、Enum_TimeZone_Seoul、Enum_TimeZone_ShangHai、Enum_TimeZone_Singapore、Enum_TimeZone_Taipei、Enum_TimeZone_Tokyo、Enum_TimeZone_Berlin、Enum_TimeZone_London、Enum_TimeZone_Chicago、Enum_TimeZone_New_York、Enum_TimeZone_Reykjavik |
| **opType**            | Integer  | 期权类型 |
| **strikePrice**       | Numeric  | 期权执行价格 |
