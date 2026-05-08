---
title: "TradingCloseDateTime-获取输入时间的交易收盘时间点"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=641"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "641"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# TradingCloseDateTime-获取输入时间的交易收盘时间点

### TradingCloseDateTime-获取输入时间的交易收盘时间点

```cpp
TimeStamp TradingCloseDateTime(String symbol, TimeStamp dateTime, Integer days = 0)
```

**说明：**

> 获取输入时间的交易收盘时间点。<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbol   | String  | 合约代码 |
| dateTime | TimeStamp | <a href="/helper?product_id=999&search=日期时间&type=search" target=_blank>日期时间</a> |
| days     | Integer | 偏移交易日,预留字段 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| TimeStamp | 交易收盘<a href="/helper?product_id=999&search=时间点&type=search" target=_blank>时间点</a> |

**示例：**

```cpp
Events
    OnReady()
    {
        Numeric ret = TradingCloseDateTime("000001.SZSE", 20201029, 1);
        Print("TradingCloseDateTime:" + Text(ret));
        ret = TradingCloseDateTime("CL888.NYMEX", 20201029, 1);
        Print("TradingCloseDateTime:" + Text(ret));
    }
```
