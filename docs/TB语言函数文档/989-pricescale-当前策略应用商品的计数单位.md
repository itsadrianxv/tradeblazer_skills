---
title: "PriceScale-当前策略应用商品的计数单位"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=989"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "989"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# PriceScale-当前策略应用商品的计数单位

### PriceScale-当前策略应用商品的计数单位

```cpp
Numeric PriceScale()
```

**说明：**

> 当前策略应用商品的计数单位，支持bar回溯。<br>
> 深圳A股报价精确到小数点2位，因此其PriceScale等于1/100；<br>
> 上海B股报价精确到小数点3位，因此其PriceScale等于1/1000。 

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 当前策略应用商品的计数单位 |

**示例：**

```cpp
Events
    OnReady()
    {
        Print("PriceScale:" + Text(PriceScale()));
    }
```
