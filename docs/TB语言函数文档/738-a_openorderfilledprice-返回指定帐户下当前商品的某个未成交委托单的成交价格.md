---
title: "A_OpenOrderFilledPrice-返回指定帐户下当前商品的某个未成交委托单的成交价格"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=738"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "738"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_OpenOrderFilledPrice-返回指定帐户下当前商品的某个未成交委托单的成交价格

### A_OpenOrderFilledPrice-返回指定帐户下当前商品的某个未成交委托单的成交价格

```cpp
Numeric A_OpenOrderFilledPrice(Integer nIndex = 0, Integer accountIndex = 0)
```

**说明：**

> 返回当前策略应用的帐户下当前商品的某个未成交委托单的成交价格。<br>
> 只有当前委托单为部分成交时，该函数才会返回有效值。该成交价格可能为多个成交价格的平均值。<br>
> 注：不能使用于历史测试，仅适用于实时行情交易。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| nIndex | Integer | 当日委托单数组的索引值，以1为基值递增，nIndex=0时取最后提交的委托单数据 |
| accountIndex | Integer | 账户下标索引 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 某个未成交委托单的成交价格 |

**示例：**

```cpp
Events
    OnReady()
    {
        Integer i;
        For i = 0 To A_AccountCount - 1
        {
            Range[0:DataCount - 1]
            {
                Integer j;
                For j = 0 To A_GetOpenOrderCount(i) - 1
                {
                    Print("OrderIndex:" + Text(j));
                    Numeric value = A_OpenOrderFilledPrice(j, i);
                    Print("A_OpenOrderFilledPrice:" + Text(value));
                }
            }
        }
    }
```

<a href="/helper?product_id=999&search= [ 案例：账户委托信息展示 ] &type=search" target=_blank> [ 案例：账户委托信息展示 ] </a>
