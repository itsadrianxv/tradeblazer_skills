---
title: "PreTradingDay-获取上一个交易日"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=637"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "637"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# PreTradingDay-获取上一个交易日

### PreTradingDay-获取上一个交易日

```cpp
TimeStamp PreTradingDay(TimeStamp date,Integer offset = 1)
TimeStamp PreTradingDay(String symbol, TimeStamp date,Integer offset = 1)
```

**说明：**

> 获取当前合约或指定合约下指定日期的上一个交易日。<br>
> v1.3.3.0版本修改。
  v1.3.8.8版本修改

**参数：**

| 参数名 | 类型      | 说明                                       |
| ------ | --------- | ------------------------------------------ |
| symbol | String    | 合约代码                                   |
| date   | TimeStamp | [日期](#48.14 TimeStamp-毫秒时间)          |
| offset | Integer   | 偏移量,默认值为1,小于等于1表示上一日交易日 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| TimeStamp | 上一个<a href="/helper?product_id=999&search=交易日&type=search" target=_blank>交易日</a> |

**示例：**

Vars
    Global Integer id(0);

Events
    OnInit()
    {
         id = SubscribeBar("000001.SZSE", "1d", 20201029, 20210101);
    }

    OnReady()
    {
        Numeric ret = data[id].PreTradingDay(20201029);
        Print("PreTradingDay:" + Text(ret));
		ret = data[id].PreTradingDay(20201029,2);
		Print("上两个交易日:" + Text(ret));
        ret = PreTradingDay("CL888.NYMEX", 20201029);
        Print("PreTradingDay:" + Text(ret));
		ret = data[id].PreTradingDay("CL888.NYMEX",20201029,2);
		Print("CL888.NYMEX,上两个交易日:" + Text(ret));
		
    }
