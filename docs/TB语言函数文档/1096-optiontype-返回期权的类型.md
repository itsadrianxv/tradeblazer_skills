---
title: "OptionType-返回期权的类型"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1096"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1096"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# OptionType-返回期权的类型

### OptionType-返回期权的类型 

```cpp
Integer OptionType()
```

**说明：**

> 返回期权的类型，是看涨还是看跌期权，支持bar回溯。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 期权的类型 |

**示例：**

```cpp
Events
    OnReady()
    {
        Print("OptionType:" + IIFString(OptionType == Enum_CallOption, "看涨", "看跌"));
    }
```
