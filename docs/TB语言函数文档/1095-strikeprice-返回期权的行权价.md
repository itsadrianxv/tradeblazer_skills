---
title: "StrikePrice-返回期权的行权价"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1095"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1095"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# StrikePrice-返回期权的行权价

### StrikePrice-返回期权的行权价 

```cpp
Numeric StrikePrice()
```

**说明：**

> 获取当前应用期权商品的行权价，支持bar回溯。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 期权的行权价 |

**示例：**

```cpp
Events
    OnReady()
    {
        Print("StrikePrice:" + Text(StrikePrice));
    }
```
