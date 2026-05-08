---
title: "IsTradingDay-判断传入的日期时间参数对应的交易日和参数的日期是不是同一天"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=635"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "635"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# IsTradingDay-判断传入的日期时间参数对应的交易日和参数的日期是不是同一天

### IsTradingDay-判断传入的日期时间参数对应的交易日和参数的日期是不是同一天

```cpp
Bool IsTradingDay(TimeStamp date)
Bool IsTradingDay(String symbol, TimeStamp date)
```

**说明：**

> 判断当前合约或指定合约下判断传入的日期时间参数对应的交易日和参数的日期是不是同一天。<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbol | String  | 合约代码 |
| date   | TimeStamp | <a href="/helper?product_id=999&search=日期&type=search" target=_blank>日期</a> |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 是交易日返回True，不是返回False |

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
        Bool ret = data[id].IsTradingDay(20201029);
        Print("IsTradingDay:" + IIFString(ret, "True", "False"));
        ret = IsTradingDay("CL888.NYMEX", 20201029);
        Print("IsTradingDay:" + IIFString(ret, "True", "False"));
    }
```
