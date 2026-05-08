---
title: "TradingDate-根据当前bar时间或指定时间，获取交易日"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=643"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "643"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# TradingDate-根据当前bar时间或指定时间，获取交易日

### TradingDate-根据当前bar时间或指定时间，获取交易日

```cpp
TimeStamp TradingDate()
TimeStamp TradingDate(TimeStamp dateTime)
TimeStamp TradingDate(String symbol, TimeStamp dateTime)
```

**说明：**

> 根据当前bar时间或指定时间，获取交易日，TradingDate()支持bar回溯。<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbol   | String  | 合约代码 |
| dateTime | TimeStamp | 指定<a href="/helper?product_id=999&search=日期时间&type=search" target=_blank>日期时间</a> |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| TimeStamp | <a href="/helper?product_id=999&search=交易日&type=search" target=_blank>交易日</a> |

**示例：**

```cpp
Vars
    Global Integer id(0);

Events
    OnInit()
    {
         id = SubscribeBar("000001.SZSE", "1d", 20201029, 20210101);
    }

    OnReady()
    {
        Numeric ret = TradingDate();
        Print("TradingDate:" + Text(ret));
        ret = TradingDate(20201029);
        Print("TradingDate:" + Text(ret));
        ret = TradingDate("CL888.NYMEX", 20201029);
        Print("TradingDate:" + Text(ret));
    }
```
