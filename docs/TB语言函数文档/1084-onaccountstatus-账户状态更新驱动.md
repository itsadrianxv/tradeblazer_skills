---
title: "OnAccountStatus-账户状态更新驱动"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1084"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1084"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# OnAccountStatus-账户状态更新驱动

### OnAccountStatus-账户状态更新驱动 

```cpp
void OnAccountStatus(AccountStatusRef status)
```

**说明：**

> 账户状态更新驱动。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| status | AccountStatusRef | 表示账户状态结构体 |

**返回值：** 无

**示例：**

```cpp
Events
    OnAccountStatus(AccountStatusRef antStatus)
    {
        Print("OnAccountStatus:" + Text(antStatus));
    }
```
