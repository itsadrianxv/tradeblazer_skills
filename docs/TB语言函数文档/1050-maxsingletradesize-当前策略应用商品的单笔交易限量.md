---
title: "MaxSingleTradeSize-当前策略应用商品的单笔交易限量"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1050"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1050"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# MaxSingleTradeSize-当前策略应用商品的单笔交易限量

### MaxSingleTradeSize-当前策略应用商品的单笔交易限量 

```cpp
Integer MaxSingleTradeSize()
```

**说明：**

> 当前策略应用商品的单笔交易限量，对于不能交易的商品，返回无效值，对于无限量的商品，返回0。（暂不支持）

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 当前策略应用商品的单笔交易限量 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("MaxSingleTradeSize:" + Text(MaxSingleTradeSize));
    }
```
