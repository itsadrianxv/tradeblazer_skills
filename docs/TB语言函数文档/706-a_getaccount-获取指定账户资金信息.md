---
title: "A_GetAccount-获取指定账户资金信息"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=706"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "706"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_GetAccount-获取指定账户资金信息

### 15.10 A_GetAccount-获取指定账户资金信息

```cpp
Bool A_GetAccount(AccountRef accounts, Integer accountIndex = 0)
```

**说明：**

> 获取指定账户资金信息。<br>
> 注：不能使用于历史测试，仅适用于实时行情交易。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| accounts     | AccountRef | 资金信息 |
| accountIndex | Integer | 账户下标索引 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示获取成功，False表示获取失败 |

**示例：**

```cpp
Events
    OnReady()
    {
        Integer i;
        For i = 0 To A_AccountCount - 1
        {
            String id = A_AccountID(i);
            Account acc;
            Bool ret = A_GetAccount(acc, i);
            Print("accountId:" + id + ",A_GetAccount:" + IIFString(ret,"True","False") + ",value:" + Text(acc));
        }
    }
```

### 15.11 A_GetAccount-获取指定账户资金信息，与策略单元绑定无关

```CPP
Bool A_GetAccount(AccountRef accounts, String AccountId,Integer brorkerId = 0)
```

**说明：**

> 获取指定账户资金信息,与策略单元绑定无关，需要登陆交易账户<br>
> 注：不能使用于历史测试，仅适用于实时行情交易。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| accounts     | AccountRef | 资金信息 |
| AccountId | String | 账户ID |
| brorkerId | Integer | 券商ID，默认为0，表示不考虑券商ID,取第一个匹配账号资金信息  |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示获取成功，False表示获取失败 |

**示例：**

```CPP
Events
    OnReady()
    {
        Account acc;
		Bool ret = A_GetAccount(acc, "资金账号");
		Print("A_GetAccount:" + IIFString(ret,"True","False") + ",value:" + Text(acc));
    }
```
