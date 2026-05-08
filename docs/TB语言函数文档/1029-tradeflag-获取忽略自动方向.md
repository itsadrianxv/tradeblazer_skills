---
title: "TradeFlag-获取忽略自动方向"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1029"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1029"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# TradeFlag-获取忽略自动方向

### TradeFlag-获取忽略自动方向 

```cpp
Integer TradeFlag()
```

**说明：**

> 获取忽略自动方向。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | <a href="/helper?product_id=999&search=忽略自动方向&type=search" target=_blank>忽略自动方向</a>，包含Enum_Trade_Ignore_Buy()、Enum_Trade_Ignore_Sell()、Enum_Trade_Ignore_SellShort()、Enum_Trade_Ignore_Buy2Cover() |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("TradeFlag:" + Text(TradeFlag()));
        //忽略自动
        AddTradeFlag(Enum_Trade_Ignore_Buy);
        AddTradeFlag(Enum_Trade_Ignore_Sell);
        //获取忽略自动方向
        Print("TradeFlag:" + Text(TradeFlag()));
        Print("BitHas:" + IIFString(BitHas(TradeFlag, Enum_Trade_Ignore_Buy),"True","False"));
        Print("BitHas:" + IIFString(BitHas(TradeFlag, Enum_Trade_Ignore_Sell),"True","False"));
    }
```
