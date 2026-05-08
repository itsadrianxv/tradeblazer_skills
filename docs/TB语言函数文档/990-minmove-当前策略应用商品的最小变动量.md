---
title: "MinMove-当前策略应用商品的最小变动量"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=990"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "990"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# MinMove-当前策略应用商品的最小变动量

### MinMove-当前策略应用商品的最小变动量 

```cpp
Integer MinMove()
```

**说明：**

> 当前策略应用商品的最小变动量，支持bar回溯。<br>
> MinMove = 最小变动值/ PriceScale。<br>
> 上海A股的最小变动值0.01元，其PriceScale =0.01，因此其MinMove等于1；<br>
> 沪铝的最小变动值为5，其PriceScale =1，因此其MinMove等于5。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 当前策略应用商品的最小变动量 |

**示例：**

```cpp
Events
    OnReady()
    {
        Print("MinMove:" + Text(MinMove()));
    }
```
