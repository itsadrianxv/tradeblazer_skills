---
title: "Enum_Signal-信号标志"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1179"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1179"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Enum_Signal-信号标志

### Enum_Signal-信号标志

| 函数                 | 类型 | 结果 | 说明 |
| -------------------- | ---- | ---- | ---- |
| Enum_Signal_UnCorrectPrice | Integer | 1(2<sup>0</sup>) | 返回不矫正价格标识枚举值 |
| Enum_Signal_NotSend        | Integer | 2(2<sup>1</sup>) | 返回信号不委托标识枚举值     |
| Enum_Signal_SwapPosition   | Integer | 8(2<sup>3</sup>) | 返回系统换仓信号枚举值   |
| Enum_Signal_History        | Integer | 32(2<sup>5</sup>) | 返回历史信号枚举值       |
| Enum_Signal_Additional     | Integer | 128(2<sup>7</sup>) | 返回补充信号枚举值       |

备注：Enum_Signal_UnCorrectPrice，给Buy，Sell，BuyToCover，SellShort函数中correctFlag赋值，correctFlag 默认为0，0标识矫正价格，Enum_Signal_UnCorrectPrice表示不矫正价格。
