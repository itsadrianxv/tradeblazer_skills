---
title: "TradingTotalSecs-获取两时间点之间的可交易秒数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=642"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "642"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# TradingTotalSecs-获取两时间点之间的可交易秒数

### TradingTotalSecs-获取两时间点之间的可交易秒数

```cpp
Integer TradingTotalSecs(String symbol, TimeStamp beginDatetime, TimeStamp endDatetime)
```

**说明：**

> 获取两时间点之间的可交易秒数，不支持跨交易日。<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbol        | String  | 合约代码 |
| beginDatetime | TimeStamp | 起始<a href="/helper?product_id=999&search=日期时间&type=search" target=_blank>日期时间</a> |
| endDatetime   | TimeStamp | 结束<a href="/helper?product_id=999&search=日期时间&type=search" target=_blank>日期时间</a> |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 两时间点之间的可交易秒数 |

**示例：**

```cpp
Events
    OnReady()
    {
        Numeric ret = TradingTotalSecs("000001.SZSE", 20201029, 20201029.15);
        Print("TradingTotalSecs:" + Text(ret));
        ret = TradingTotalSecs("CL888.NYMEX", 20201029, 20201029.05);
        Print("TradingTotalSecs:" + Text(ret));
    }
```
