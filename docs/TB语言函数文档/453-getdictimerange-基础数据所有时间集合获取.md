---
title: "GetDicTimeRange-基础数据所有时间集合获取"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=453"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "453"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetDicTimeRange-基础数据所有时间集合获取

### 7.12 GetDicTimeRange-指定键名和关联标的获取基础数据所有时间集合

```
void GetDicTimeRange(String name,String symbol, ArrayRef<Numeric> arr, TimeStamp beginTime = 0, TimeStamp endTime = -1)
void GetDicTimeRange(String name,String symbol, ArrayRef<TimeStamp> arr, TimeStamp beginTime = 0, TimeStamp endTime = -1)
```

**说明：**

> 指定键名和关联标的获取基础数据所有时间集合。<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| name      | String            | 基础数据的键名 |
| symbol    | String            | 基础数据的关联名 |
| arr       | ArrayRef<Numeric>、ArrayRef<TimeStamp> | 基础数据的时间集合 |
| beginTime | TimeStamp           | 开始[时间](#48.14 TimeStamp-毫秒时间),默认从0开始 |
| endTime   | TimeStamp           | 终止[时间](#48.14 TimeStamp-毫秒时间)，默认最大时间 |

**返回值：**无

**示例：**

```
Events
    OnInit()
    {
        Array<Numeric> dicTimes;
        GetDicTimeRange("TB_ROLLOVER", "cu888.SHFE", dicTimes);
        Print("GetDicTimeRange:" + TextArray(dicTimes));
        
        Array<TimeStamp> dicTimes2;
        GetDicTimeRange("TB_ROLLOVER", "cu888.SHFE", dicTimes2);
        Print("GetDicTimeRange:");
        Integer i;
        For i = 0 To GetArraySize(dicTimes2) - 1
        {
            Print("i:" + Text(i) + ",value:" + Text(dicTimes2[i]));
        }
    }
```

[案例](#50.1 获取基础数据关联信息)
