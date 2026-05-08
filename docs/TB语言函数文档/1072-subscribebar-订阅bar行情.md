---
title: "SubscribeBar-订阅bar行情"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1072"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1072"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SubscribeBar-订阅bar行情

### SubscribeBar-订阅bar行情

```cpp
Integer SubscribeBar(String symbol, String freq, TimeStamp beginDatetime = 0, TimeStamp endDatetime = 0, Integer flag = 0)
```

**说明：**

> 订阅bar行情 ，如果是在非OnInit事件调用，增加或减少数据源，会重运行，相当于多调用ReRun。可通过commentary或者print等工具和symbol函数来获取当前品种的正确代码。<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbol        | String  | 合约代码 |
| freq          | String  | 订阅频率 "mon":月，"w":周，"d":日，"h":时，"m":分，"s":秒，"tick":tick，字符串前面可以添加数字，如"3d"表示周期是3天 |
| beginDatetime | TimeStamp | 开始<a href="/helper?product_id=999&search=时间&type=search" target=_blank>时间</a>，默认为0，表示从当前时间开始 |
| endDatetime   | TimeStamp | 结束<a href="/helper?product_id=999&search=时间&type=search" target=_blank>时间</a>，默认为0，表示订阅实时行情 |
| flag          | Integer | <a href="/helper?product_id=999&search=行情标志&type=search" target=_blank>行情标志</a>，默认为0，无操作。Enum_Data_OnlyNight()表示仅夜盘，Enum_Data_OnlyDay()表示仅日盘，Enum_Data_RolloverBackWard()表示后复权，可做或运算，表示多种情况 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 订阅成功返回数据源索引号，订阅失败返回无效值 |

**示例：**

```cpp
Events
    OnInit()
    {
        SubscribeBar(Symbol, Frequency, BeginDateTime, 0, Enum_Data_RolloverBackWard);
    }
```
