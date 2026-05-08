---
title: "A_BindTradeAccount-绑定交易账号"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=763"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "763"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_BindTradeAccount-绑定交易账号

### A_BindTradeAccount-绑定交易账号

```cpp
Bool A_BindTradeAccount(String accountId, Numeric rate = 1, Integer brorkerId = 0)
```

**说明：**

> 绑定交易帐号，仅在OnInit和OnReady中设置有效，券商ID可不填，券商ID仅在存在相同账户ID时用于区分。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| accountId | String  | 账户ID |
| rate      | Numeric | 账户倍数，默认为1 |
| brorkerId | Integer | 券商ID，默认为0 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示绑定成功，False表示绑定失败 |

**示例：**

```cpp
Events
    OnReady()
    {
        Print("A_AccountCount:" + Text(A_AccountCount));
        //绑定交易账号
        Bool ret = A_BindTradeAccount("rivtest003");
        Print("A_BindTradeAccount:" + IIFString(ret, "True", "False"));
        ret = A_BindTradeAccount("rivtest004");
        Print("A_BindTradeAccount:" + IIFString(ret, "True", "False"));
        ret = A_BindTradeAccount("rivtest005");
        Print("A_BindTradeAccount:" + IIFString(ret, "True", "False"));
        Print("A_AccountCount:" + Text(A_AccountCount));
    }
```

<a href="https://www.tbquant.net/helper?navigate=tbfn&cid=1450" target=_blank> [ 案例：设置账户倍数 ] </a>
