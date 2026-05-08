---
title: "TradingOpenDateTime-获取当前bar或指定合约输入时间的交易开盘时间点"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=640"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "640"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# TradingOpenDateTime-获取当前bar或指定合约输入时间的交易开盘时间点

### TradingOpenDateTime-获取当前bar或指定合约输入时间的交易开盘时间点

```cpp
TimeStamp TradingOpenDateTime(TimeStamp dateTime, Integer days = 0)
TimeStamp TradingOpenDateTime(String symbol,TimeStamp dateTime,Integer days = 0)
```

**说明：**

> 获取当前bar或指定合约输入时间的交易开盘时间点，支持偏移交易日。<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbol   | String  | 合约代码 |
| dateTime | TimeStamp | <a href="/helper?product_id=999&search=日期时间&type=search" target=_blank>日期时间</a> |
| days     | Integer | 偏移交易日,默认为0，不偏移 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| TimeStamp | 交易开盘<a href="/helper?product_id=999&search=时间点&type=search" target=_blank>时间点</a> |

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
        Numeric ret = data[id].TradingOpenDateTime(20201029, 1);
        Print("TradingOpenDateTime:" + Text(ret));
        ret = TradingOpenDateTime("CL888.NYMEX", 20201029, 1);
        Print("TradingOpenDateTime:" + Text(ret));
    }
```
