---
title: "OptionStyle-返回期权的行权方式"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1097"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1097"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# OptionStyle-返回期权的行权方式

### OptionStyle-返回期权的行权方式 

```cpp
Integer OptionStyle()
```

**说明：**

> 返回期权的行权方式，欧式还是美式，支持bar回溯。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | <a href="/helper?product_id=999&search=期权的行权方式&type=search" target=_blank>期权的行权方式</a> |

**示例：**

```cpp
Events
    OnReady()
    {
        Print("OptionStyle:" + IIFString(OptionStyle == Enum_AmericanOption, "美式", "欧式"));
    }
```
