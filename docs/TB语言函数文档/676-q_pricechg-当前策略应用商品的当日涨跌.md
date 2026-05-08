---
title: "Q_PriceChg-当前策略应用商品的当日涨跌"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=676"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "676"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Q_PriceChg-当前策略应用商品的当日涨跌

### Q_PriceChg-当前策略应用商品的当日涨跌

```cpp
Numeric Q_PriceChg()
```

**说明：**

> 当前策略应用商品的当日涨跌。<br>
> 注：不能使用于历史测试，仅适用于实时行情交易。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 当日涨跌 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        if(BarStatus == 2)
        {
            Print("Q_PriceChg:" + Text(Q_PriceChg()));
        }
    }
```

<a href="/helper?product_id=999&search=[ 案例：实时行情展示 ]&type=search" target=_blank>[ 案例：实时行情展示 ]</a>
