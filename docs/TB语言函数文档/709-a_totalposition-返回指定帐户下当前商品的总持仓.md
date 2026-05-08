---
title: "A_TotalPosition-返回指定帐户下当前商品的总持仓"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=709"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "709"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_TotalPosition-返回指定帐户下当前商品的总持仓

### A_TotalPosition-返回指定帐户下当前商品的总持仓

```cpp
Numeric A_TotalPosition(Integer accountIndex = 0)
```

**说明：**

> 返回当前策略应用的帐户下当前商品的总持仓。<br>
> 该持仓为所有持仓的合计值，正数表示多仓，负数表示空仓，零为无持仓。<br>
> 注：不能使用于历史测试，仅适用于实时行情交易。 <br>

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| accountIndex | Integer | 账户下标索引 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 总持仓 |

**示例：**

```cpp
Events
    OnReady()
    {
        Integer i;
        For i = 0 To A_AccountCount - 1
        {
            String id = A_AccountID(i);
            Numeric value = A_TotalPosition(i);
            Print("accountId:" + id + ",A_TotalPosition:" + Text(value));
        }
    }
```

<a href="/helper?product_id=999&search=[ 案例：账户持仓信息展示 ]&type=search" target=_blank>[ 案例：账户持仓信息展示 ]</a>
