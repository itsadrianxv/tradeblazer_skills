---
title: "A_GetOpenOrderCount-返回指定帐户下当前商品的未成交委托单数量"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=731"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "731"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_GetOpenOrderCount-返回指定帐户下当前商品的未成交委托单数量

### A_GetOpenOrderCount-返回指定帐户下当前商品的未成交委托单数量

```cpp
Integer A_GetOpenOrderCount(Integer accountIndex = 0)
```

**说明：**

> 返回当前策略应用的帐户下当前商品的未成交委托单数量。<br>
> 该函数返回委托单数量中只包含未成交的类型：部分成交和已申报。<br>
> 注：不能使用于历史测试，仅适用于实时行情交易。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| accountIndex | Integer | 账户下标索引 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 未成交委托单数量 |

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
                Print("accountId:" + A_AccountID(i) + ",symbol:" + Symbol);
                //返回指定帐户下当前商品的未成交委托单数量
                Integer openOrderCount = A_GetOpenOrderCount(i);
                Print("A_GetOpenOrderCount:" + Text(openOrderCount));
            }
        }
    }
```


<a href="/helper?product_id=999&search=[ 案例：账户委托信息展示 ]&type=search" target=_blank>[ 案例：账户委托信息展示 ]</a>
