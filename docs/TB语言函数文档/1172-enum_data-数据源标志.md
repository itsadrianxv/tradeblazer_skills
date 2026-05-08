---
title: "Enum_Data-数据源标志"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1172"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1172"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Enum_Data-数据源标志

### Enum_Data-数据源标志

| 函数                 | 类型 | 结果 | 说明 |
| -------------------- | ---- | ---- | ---- |
| Enum_Data_OnlyNight            | Integer | 1(2<sup>0</sup>) | 返回仅夜盘的枚举值             |
| Enum_Data_OnlyDay              | Integer | 2(2<sup>1</sup>) | 返回仅日盘的枚举值             |
| Enum_Data_OnlyLocal            | Integer | 4(2<sup>2</sup>) | 返回仅访问本地行情数据的枚举值 |
| Enum_Data_NoRealTime           | Integer | 32(2<sup>5</sup>) | 返回不订阅实时行情枚举值 |
| Enum_Data_RolloverForWard      | Integer | 512(2<sup>9</sup>) | 返回前复权枚举值             |
| Enum_Data_RolloverBackWard     | Integer | 1024(2<sup>10</sup>) | 返回后复权的枚举值             |
| Enum_Data_AutoSwapPosition     | Integer | 2048(2<sup>11</sup>) | 返回根据除权换月信息自动换仓的枚举值   |
| Enum_Data_StrategyQuote        | Integer | 4096(2<sup>12</sup>) | 返回策略生成的行情枚举值     |
| Enum_Data_CCData               | Integer | 8192(2<sup>13</sup>) | 返回订阅CC数据的枚举值         |
| Enum_Data_ActivePeriod         | Integer | 16384(2<sup>16</sup>) | 返回交易时间-有效交易时段枚举值 |
| Enum_Data_EndTime              | Integer | 32768(2<sup>15</sup>) | 返回K线使用结束时间的枚举值    |
| Enum_Data_NaturalTime          | Integer | 65536(2<sup>16</sup>) | 返回按自然时间分割k线枚举值 |
| Enum_Data_NoQuoteData          | Integer | 2097152(2<sup>21</sup>) | 返回不需要任何行情数据的枚举值 |
| Enum_Data_NotGenReport         | Integer | 17179869184(2<sup>34</sup>) | 返回数据源不参与生成报告的枚举值 |
| Enum_Data_RolloverRealPrice    | Integer | 34359738368(2<sup>35</sup>) | 返回除权还原真实价格的枚举值   |
| Enum_Data_IgnoreSwapSignalCalc | Integer | 68719476736(2<sup>36</sup>) | 忽略换仓信号计算标志           |
| Enum_Data_NoQuoteReuse         | Integer | 1.3743895e+11(2<sup>37</sup>) | 返回不需要行情数据复用的枚举 |
| Enum_Data_Equidistant          | Integer | 81920(2<sup>14</sup> + 2<sup>16</sup>) | 返回交易时间-连续时间等距枚举值 |
| Enum_Data_FullPeriod           | Integer | 147456(2<sup>21</sup> + 2<sup>17</sup>) | 返回交易时间-完全交易时段枚举值 |

备注：Enum_Data_IgnoreSwapSignalCalc，对于一个策略来说，换仓的这笔交易并不是策略规则产生的，所以将换仓前后的这两笔交易合并为一笔能更好的统计策略性能。合并之后，交易盈亏依旧是真实的，只不过换仓前后的这两笔交易算一笔交易，但是手续费会从测试报告中扣除。 忽略换仓时，换仓后的开仓市值为原始的开仓市值。开仓均价按照原始开仓市值计算得来。
