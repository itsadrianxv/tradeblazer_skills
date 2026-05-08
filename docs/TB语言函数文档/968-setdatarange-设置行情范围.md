---
title: "SetDataRange-设置行情范围"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=968"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "968"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetDataRange-设置行情范围

### SetDataRange-设置行情范围 

```cpp
Bool SetDataRange(String frequency, TimeStamp beginDatetime = 0, TimeStamp endDatetime = 0, Integer flag = 0)
```

**说明：**

> 设置行情范围。<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| frequency     | String  | 订阅频率 'mon':月（最多支持'1mon'），'w':周，'d':日，'h':时，'m':分，'s':秒，'tick':tick，字符串前面可以添加数字，如'3d'表示周期是3天 |
| beginDatetime | TimeStamp | 起始<a href="/helper?product_id=999&search=日期时间&type=search" target=_blank>日期时间</a>，默认为0，表示从当前时间开始 |
| endDatetime   | TimeStamp | 结束<a href="/helper?product_id=999&search=日期时间&type=search" target=_blank>日期时间</a>，默认为0，表示订阅实时行情 |
| flag          | Integer | <a href="/helper?product_id=999&search=行情标志&type=search" target=_blank>行情标志</a>，默认为0，无操作。Enum_Data_OnlyNight()表示仅夜盘，Enum_Data_OnlyDay()表示仅日盘，Enum_Data_RolloverBackWard()表示后复权，可做或运算，表示多种情况 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示成功，False表示失败 |

**示例：**

```cpp
Events
    OnInit()
    {
        //设置行情范围
        Bool ret = SetDataRange("1w", 20191223, 20210101, BitOr(Enum_Data_RolloverBackWard, Enum_Data_RolloverRealPrice));
        Print("SetDataRange:" + IIFstring(ret, "True", "False"));
    }
```
