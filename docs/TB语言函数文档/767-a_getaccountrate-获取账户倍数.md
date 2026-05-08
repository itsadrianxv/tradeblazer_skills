---
title: "A_GetAccountRate-获取账户倍数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=767"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "767"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_GetAccountRate-获取账户倍数

### A_GetAccountRate-获取账户倍数

```cpp
Numeric A_GetAccountRate(String accountId, Integer brorkerId = 0)
```

**说明：**

> 获取账号倍数，券商ID可不填，券商ID仅在存在相同账户ID时用于区分。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| accountId | String | 账户ID |
| brorkerId | Integer | 券商ID，默认为0 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 账户倍数 |

**示例：**

```cpp
Events
    OnReady()
    {
        //获取账户倍数
        Numeric rate = A_GetAccountRate("rivtest003");
        Print("A_GetAccountRate:" + Text(rate));
    }
```

<a href="/helper?product_id=999&search=[ 案例：设置账户倍数 ] &type=search" target=_blank>[ 案例：设置账户倍数 ] </a>
