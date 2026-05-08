---
title: "EffectiveDateTime-当前策略应用商品的生效时间"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=999"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "999"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# EffectiveDateTime-当前策略应用商品的生效时间

### EffectiveDateTime-当前策略应用商品的生效时间 

```cpp
TimeStamp EffectiveDateTime()
```

**说明：**

> 当前策略应用商品的生效时间，支持bar回溯。<br>
> v1.3.3.0版本修改。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| TimeStamp | 当前策略应用商品的生效<a href="/helper?product_id=999&search=时间&type=search" target=_blank>时间</a> |

**示例：**

```cpp
Events
    OnReady()
    {
        Print("EffectiveDateTime:" + Text(EffectiveDateTime()));
    }
```
