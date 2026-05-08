---
title: "A_FreeMargin-返回指定交易帐户的可用资金"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=697"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "697"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_FreeMargin-返回指定交易帐户的可用资金

### A_FreeMargin-返回指定交易帐户的可用资金

```cpp
Numeric A_FreeMargin(Integer accountIndex = 0)
```

**说明：**

> 返回当前策略应用的交易帐户的可用资金。<br>
> 注：不能使用于历史测试，仅适用于实时行情交易。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| accountIndex | Integer | 账户下标索引 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 可用资金 |

**示例：**

```cpp
Events
    OnReady()
    {
        Integer i;
        For i = 0 To A_AccountCount - 1
        {
            String id = A_AccountID(i);
            Numeric value = A_FreeMargin(i);
            Print("accountId:" + id + ",A_FreeMargin:" + Text(value));
        }
    }
```

<a href="/helper?product_id=999&search= [ 案例：账户资金信息展示 ] &type=search" target=_blank> [ 案例：账户资金信息展示 ] </a>
