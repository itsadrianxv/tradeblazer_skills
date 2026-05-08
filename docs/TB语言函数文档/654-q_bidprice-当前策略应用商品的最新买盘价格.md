---
title: "Q_BidPrice-当前策略应用商品的最新买盘价格"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=654"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "654"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Q_BidPrice-当前策略应用商品的最新买盘价格

### Q_BidPrice-当前策略应用商品的最新买盘价格

```cpp
Numeric Q_BidPrice(Integer nIndex=0)
```

**说明：**

> 当前策略应用商品的最新买盘价格。如果Index小于0或者大于等于BidAskSize，则返回无效值。<br>
> 注：不能使用于历史测试，仅适用于实时行情交易。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| nIndex | Integer | 买卖盘数组的索引值，以0为基值递增，默认值为0 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 最新买盘价格 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        if(BarStatus == 2)
        {
            Print("Q_BidPrice:" + Text(Q_BidPrice()));
        }
    }
```

<a href="/helper?product_id=999&search=[ 案例：实时行情展示 ] &type=search" target=_blank>[ 案例：实时行情展示 ] </a>
