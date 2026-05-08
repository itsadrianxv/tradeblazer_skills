---
title: "SetBasePeriod-设置基础周期，历史数据以基础周期频率执行"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1077"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1077"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetBasePeriod-设置基础周期，历史数据以基础周期频率执行

```cpp
Bool SetBasePeriod(String frequency /* 频率 */,TimeStamp beginDatetime /* 起始日期时间 */ = 0);
```

**变更记录：**
| 版本 | 版本号 | 操作 | 说明 |
| ---- | ---- | ---- | ---- |
| TBQuant|v1.3.9.8 | 添加 ||
| TBQuant|v1.3.9.9 | 删除 ||
| TBLeader|v1.0.0.0 | 添加 ||
| TBQuant3|v3.0.0.0 | 添加 ||

**说明：**

> 1.在OnInit事件中调用
> 2.frequency支持秒以及秒以上周期，不支持tick周期
> 3.如果小周期的数据范围就是单元属性设置里面的起始和终止时间，涵盖了大周期的。并且大周期是小周期的整数倍、且复权设置相同。比如日线对5min是整数倍，3min对2min就不是整数倍。这种情况下，可以不用设置SetBasePeriod,软件会自动启用这个设置。
> 4.使用此函数，如果原始样本范围是固定样本量方式，会默认转为起始和终止时间。
> 5.使用此函数，如果本单元其他图层K线周期刚好是设置的周期，默认按基础周期统一数据属性，如复权属性，cc数据等

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| frequency        | String  | 频率 |
| beginDatetime        | TimeStamp  | 起始[日期时间](#48.14 TimeStamp-毫秒时间) |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True,执行成功;False,执行失败 |

**示例：**

```cpp
Events
    OnInit()
    {
        SetBasePeriod("1m");
    }
```
