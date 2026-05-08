---
title: "GetSessionDateTime-获取指定日期时间的交易日期时间段"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=647"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "647"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetSessionDateTime-获取指定日期时间的交易日期时间段

### GetSessionDateTime-获取指定日期时间的交易日期时间段 

```cpp
void GetSessionDateTime(String symbol, TimeStamp dateTime, ArrayRef<Array<TimeStamp>> sessions)
```

**说明：**

> 获取指定交易时间段的结束时间。<br>
> v1.3.3.3.p1版本新增。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbol   | String | 合约代码 |
| dateTime | TimeStamp | 日期时间 |
| sessions | ArrayRef<Array&lt;TimeStamp&gt;> | 交易日期时间段 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| TimeStamp | 指定交易时间段的结束<a href="/helper?product_id=999&search=时间&type=search" target=_blank>时间</a>  |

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
        Array<Array<TimeStamp>> sessions;
        GetSessionDateTime("000001.SZSE", 20201102, sessions);
        Print("GetSessionDateTime:");
        Integer i;
        For i = 0 To GetArraySize(sessions) - 1
        {
            Integer j;
            For j = 0 To GetArraySize(sessions[i]) - 1
            {
                Print("i:" + Text(i) + ",j:" + Text(j) + ",value:" + Text(sessions[i][j]));
            }
        }
    }
```
