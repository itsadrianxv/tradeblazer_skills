---
title: "Q_OpenInt-当前策略应用商品的持仓量"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=670"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "670"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Q_OpenInt-当前策略应用商品的持仓量

### Q_OpenInt-当前策略应用商品的持仓量

```cpp
Numeric Q_OpenInt()
```

**说明：**

> 当前策略应用商品的持仓量，单位为手。仅对期货有效，其他商品返回无效值。<br>
> 注：不能使用于历史测试，仅适用于实时行情交易。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 持仓量 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        if(BarStatus == 2)
        {
            Print("Q_OpenInt:" + Text(Q_OpenInt()));
        }
    }
```

<a href="/helper?product_id=999&search=[ 案例：实时行情展示 ] &type=search" target=_blank>[ 案例：实时行情展示 ] </a>
