---
title: "SubscribeBarCounts-根据样本量订阅bar行情"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1076"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1076"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SubscribeBarCounts-根据样本量订阅bar行情

### SubscribeBarCounts-根据样本量订阅bar行情

Integer SubscribeBarCounts(String symbol, String freq, Integer reqCount, Integer flag = 0)

**变更记录：**

| 版本             | 操作 | 说明 |
| ---------------- | ---- | ---- |
| TBQuantV1.3.8.8  | 添加 |      |
| TBLeaderV1.0.0.0 | 添加 |      |

**说明：**

> 根据数据样本量订阅bar行情 ，如果是在非OnInit事件调用，增加或减少数据源，会重运行，相当于多调用ReRun。可通过commentary或者print等工具和symbol函数来获取当前品种的正确代码。<br>

**参数：**

| 参数名   | 类型    | 说明                                                         |
| -------- | ------- | ------------------------------------------------------------ |
| symbol   | String  | 合约代码                                                     |
| freq     | String  | 订阅频率 'mon':月，'w':周，'d':日，'h':时，'m':分，'s':秒，'tick':tick，字符串前面可以添加数字，如'3d'表示周期是3天 |
| reqCount | Integer | 数据样本量大小                                               |
| flag     | Integer | [行情标志](#47.9 Enum_Data-数据源标志)，默认为0，无操作。Enum_Data_OnlyNight()表示仅夜盘，Enum_Data_OnlyDay()表示仅日盘，Enum_Data_RolloverBackWard()表示后复权，可做或运算，表示多种情况 |

**返回值：**

| 类型    | 说明                                         |
| ------- | -------------------------------------------- |
| Integer | 订阅成功返回数据源索引号，订阅失败返回无效值 |

**示例：**

```cpp
Events
    OnInit()
    {
        SubscribeBarCounts(Symbol, Frequency, 1000, Enum_Data_RolloverBackWard);
    }
```
