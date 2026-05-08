---
title: "GetOffsetTradingDay-获取合约在指定时间段的所有交易日数量"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=2974"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "2974"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetOffsetTradingDay-获取合约在指定时间段的所有交易日数量

### 12.16 GetOffsetTradingDay-获取合约在指定时间段的所有交易日数量

```
Integer GetOffsetTradingDay(TimeStamp beginDateTime ,TimeStamp endDateTime);
Integer GetOffsetTradingDay(String symbol /*合约代码*/, TimeStamp beginDateTime , TimeStamp endDateTime);
```

**变更记录：**

| 版本 | 版本号 | 操作 | 说明 |
| ---- | ---- | ---- | ---- |
| TBQuant|v1.4.4.0 | 添加 ||
| TBLeader|v1.3.56 | 添加 ||
| TBQuant3|v3.2.36 | 添加 ||

**说明：**

> 获取当前合约或指定合约在开始时间和结束时间之间的所有交易日数量。<br>

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbol | String | 指定合约代码 |
| beginDateTime | TimeStamp | 开始时间 |
| endDateTime | TimeStamp | 结束时间 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 所有交易日数量 |

**示例：**

```
Events
    OnReady()
    {
        Print("tradingdays = "+ Text(GetOffsetTradingDay(BeginDateTime(),SystemDateTime())));
    }
```
