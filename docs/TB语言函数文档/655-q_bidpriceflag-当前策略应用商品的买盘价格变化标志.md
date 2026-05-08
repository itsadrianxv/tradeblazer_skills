---
title: "Q_BidPriceFlag-当前策略应用商品的买盘价格变化标志"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=655"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "655"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Q_BidPriceFlag-当前策略应用商品的买盘价格变化标志

### Q_BidPriceFlag-当前策略应用商品的买盘价格变化标志(已废弃)

```cpp
Integer Q_BidPriceFlag()
```

**说明：**

> 当前策略应用商品的买盘价格变化标志，1为上涨，-1为下跌，0为不变。<br>
> 注：不能使用于历史测试，仅适用于实时行情交易。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 买盘价格变化标志 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        if(BarStatus == 2)
        {
            Print("Q_BidPriceFlag:" + Text(Q_BidPriceFlag()));
        }
    }
```

<a href="/helper?product_id=999&search=[ 案例：实时行情展示 ] &type=search" target=_blank>[ 案例：实时行情展示 ] </a>
