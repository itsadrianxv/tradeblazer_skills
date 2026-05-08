---
title: "NextTradingDateTime-获取某个时间最近的交易时间"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=639"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "639"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# NextTradingDateTime-获取某个时间最近的交易时间

### NextTradingDateTime-获取某个时间最近的交易时间

```cpp
TimeStamp NextTradingDateTime(TimeStamp dateTime, Integer tradingSecsOffset = 0)
```

**说明：**

> 获取某个时间最近的交易时间，若某个时间在交易日的交易时段内，则返回该时间本身。<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| dateTime          | TimeStamp | 某个<a href="/helper?product_id=999&search=时间点&type=search" target=_blank>时间点</a> |
| tradingSecsOffset | Integer | 交易时段偏移，基于当前最近的交易时间，单位为秒，默认为0，不偏移；为正数，则往后偏移N秒的交易时间；为负数，则往前偏移N秒的交易时间 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| TimeStamp| 某个时间最近的交易<a href="/helper?product_id=999&search=时间&type=search" target=_blank>时间</a> |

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
        Numeric ret = data[id].NextTradingDateTime(20201029);
        Print("NextTradingDateTime:" + Text(ret));
    }
```
