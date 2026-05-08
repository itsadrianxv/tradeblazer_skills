---
title: "A_OpenOrderComment-根据索引取委托注释，只针对未成交单的索引"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=734"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "734"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_OpenOrderComment-根据索引取委托注释，只针对未成交单的索引

### A_OpenOrderComment-根据索引取委托注释，只针对未成交单的索引

```cpp
String A_OpenOrderComment(Integer nIndex = 0, Integer accountIndex = 0)
```

**说明：**

> 根据索引取委托注释，只针对未成交单的索引。<br>
> 注：不能使用于历史测试，仅适用于实时行情交易。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| nIndex | Integer | 当日委托单数组的索引值，以1为基值递增，nIndex=0时取最后提交的委托单数据 |
| accountIndex | Integer | 账户下标索引 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 委托注释 |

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
                    String value = A_OpenOrderComment(j, i);
                    Print("A_OpenOrderComment:" + value);
                }
            }
        }
    }
```

<a href="/helper?product_id=999&search=[ 案例：账户委托信息展示 ]&type=search" target=_blank>[ 案例：账户委托信息展示 ]</a>
