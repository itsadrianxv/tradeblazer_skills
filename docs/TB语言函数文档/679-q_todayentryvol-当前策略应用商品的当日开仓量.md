---
title: "Q_TodayEntryVol-当前策略应用商品的当日开仓量"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=679"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "679"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Q_TodayEntryVol-当前策略应用商品的当日开仓量

### Q_TodayEntryVol-当前策略应用商品的当日开仓量

```cpp
Numeric Q_TodayEntryVol()
```

**说明：**

> 当前策略应用商品的当日开仓量。<br>
> 注：不能使用于历史测试，仅适用于实时行情交易。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 当日开仓量 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        if(BarStatus == 2)
        {
            Print("Q_TickChg:" + Text(Q_TickChg()));
        }
    }
```

<a href="/helper?product_id=999&search=[ 案例：实时行情展示 ]&type=search" target=_blank>[ 案例：实时行情展示 ]</a>
