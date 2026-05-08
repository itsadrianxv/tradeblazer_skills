---
title: "ClearTradeFlag-清除忽略自动"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1030"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1030"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ClearTradeFlag-清除忽略自动

### ClearTradeFlag-清除忽略自动 

```cpp
void ClearTradeFlag(Integer flag)
```

**说明：**

> 清除忽略自动。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| flag   | Integer | <a href="/helper?product_id=999&search=忽略自动方向&type=search" target=_blank>忽略自动方向</a> |

**返回值：** 无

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
        //清除忽略自动
        ClearTradeFlag(Enum_Trade_Ignore_Buy);
        ClearTradeFlag(Enum_Trade_Ignore_Sell);
        Print("TradeFlag:" + Text(TradeFlag()));
        Print("BitHas:" + IIFString(BitHas(TradeFlag, Enum_Trade_Ignore_Buy),"True","False"));
        Print("BitHas:" + IIFString(BitHas(TradeFlag, Enum_Trade_Ignore_Sell),"True","False"));
    }
```
