---
title: "DateTimeToBarIndex-获取指定时间所对应的当前公式应用商品bar索引值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=801"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "801"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# DateTimeToBarIndex-获取指定时间所对应的当前公式应用商品bar索引值

### DateTimeToBarIndex-获取指定时间所对应的当前策略应用商品bar索引值

```cpp
Integer DateTimeToBarIndex(TimeStamp dateTime)
```

**说明：**

> 获取指定时间所对应的当前策略应用商品bar索引值。<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| dateTime | TimeStamp | 指定<a href="/helper?product_id=999&search=日期时间&type=search" target=_blank>日期时间</a> |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 指定时间对应的bar索引值，若指定时间在数据源范围外，返回整型 <a href="/helper?product_id=999&search=无效值&type=search" target=_blank>无效值</a> InvalidInteger |

**示例：**

```cpp
Events
    OnReady()
    {
        Print("DateTimeToBarIndex:" + Text(DateTimeToBarIndex(20210301)));
    }
```
