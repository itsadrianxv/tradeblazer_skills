---
title: "NextTradingDay-获取下一个交易日"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=638"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "638"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# NextTradingDay-获取下一个交易日

### NextTradingDay-获取下一个交易日

```cpp
TimeStamp NextTradingDay(TimeStamp date,Integer offset = 1)
TimeStamp NextTradingDay(String symbol, TimeStamp date,Integer offset = 1)
```

**说明：**

> 获取当前合约或指定合约下指定日期的下一个交易日。<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型      | 说明                                       |
| ------ | --------- | ------------------------------------------ |
| symbol | String    | 合约代码                                   |
| date   | TimeStamp | [日期](#48.14 TimeStamp-毫秒时间)          |
| offset | Integer   | 偏移量,默认值为1,小于等于1表示下一个交易日 |

**返回值：**

| 类型      | 说明                                          |
| --------- | --------------------------------------------- |
| TimeStamp | 下offset个[交易日](#48.14 TimeStamp-毫秒时间) |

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
        Numeric ret = data[id].NextTradingDay(20201029);
        Print("NextTradingDay:" + Text(ret));
		ret = data[id].NextTradingDay(20201029,2);
        Print("下两个交易日:" + Text(ret));
		ret = NextTradingDay("CL888.NYMEX", 20201029);
        Print("NextTradingDay:" + Text(ret));
        ret = NextTradingDay("CL888.NYMEX", 20201029,2);
        Print("CL888.NYMEX,下两个交易日:" + Text(ret));
    }
```
