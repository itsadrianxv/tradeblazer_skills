---
title: "Q_PreSettlePrice-当前策略应用商品的昨日结算价"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=675"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "675"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Q_PreSettlePrice-当前策略应用商品的昨日结算价

### Q_PreSettlePrice-当前策略应用商品的昨日结算价

```cpp
Numeric Q_PreSettlePrice()
```

**说明：**

> 当前策略应用商品的昨日结算价。<br>
> 注：不能使用于历史测试，仅适用于实时行情交易。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 昨日结算价 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        if(BarStatus == 2)
        {
            Print("Q_PreSettlePrice:" + Text(Q_PreSettlePrice()));
        }
    }
```

<a href="/helper?product_id=999&search=[ 案例：实时行情展示 ]&type=search" target=_blank>[ 案例：实时行情展示 ]</a>
