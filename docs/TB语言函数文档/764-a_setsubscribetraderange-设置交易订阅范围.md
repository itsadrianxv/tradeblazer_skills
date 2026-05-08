---
title: "A_SetSubscribeTradeRange-设置交易订阅范围"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=764"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "764"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# A_SetSubscribeTradeRange-设置交易订阅范围

### A_SetSubscribeTradeRange-设置交易订阅范围

```cpp
Bool A_SetSubscribeTradeRange(Integer subFlag)
```

**说明：**

> 设置交易订阅范围。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| subFlag | Integer | <a href="/helper?product_id=999&search=交易订阅范围枚举&type=search" target=_blank>交易订阅范围枚举</a>，如：Enum_Trade_Sub_All、Enum_Trade_Sub_Realtime、Enum_Trade_Sub_Today |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示设置成功，False表示设置失败 |

**示例：**

```cpp
Events
    OnReady()
    {
        //设置交易订阅范围
        Bool ret = A_SetSubscribeTradeRange(Enum_Trade_Sub_All);
        Print("A_SetSubscribeTradeRange:" + IIFString(ret, "True", "False"));
    }
    
    //资金更新函数，参数ant为资金信息结构体
    OnAccount(AccountRef ant)
    {
        Print("OnAccount:" + Text(ant));
    }
    
    //持仓更新事件函数，参数pos表示更新的持仓结构体
    OnPosition(PositionRef pos)
    {
        Print("OnPosition:" + Text(pos));
    }
  
    //策略账户仓更新事件函数，参数pos表示更新的账户仓结构体
    OnStrategyPosition(PositionRef pos)
    {
        Print("OnStrategyPosition:" + Text(pos));
    }
  
    //委托更新事件函数，参数ord表示更新的委托结构体
    OnOrder(OrderRef ord)
    {
        Print("OnOrder:" + Text(ord));
    }
  
    //成交更新事件函数，参数ordFill表示更新的成交结构体
    OnFill(FillRef ordFill)
    {
        Print("OnFill:" + Text(ordFill));
    }
```
