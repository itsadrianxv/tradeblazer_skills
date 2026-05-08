---
title: "GetSessionStartTime-获取指定交易时间段的起始时间"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=645"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "645"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetSessionStartTime-获取指定交易时间段的起始时间

### GetSessionStartTime-获取指定交易时间段的起始时间

```cpp
TimeStamp GetSessionStartTime(Integer nIndex)
```

**说明：**

> 获取指定交易时间段的起始时间。<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| nIndex | Integer | 交易时间段的索引值 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| TimeStamp | 指定交易时间段的起始<a href="/helper?product_id=999&search=时间&type=search" target=_blank>时间</a> |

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
        Integer i;
        For i = 0 To data[id].GetSessionCount() - 1
        {
            Numeric ret = data[id].GetSessionStartTime(i);
            Print("GetSessionStartTime:" + Text(ret));
        }
    }
```
