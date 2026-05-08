---
title: "CurrencySymbol-当前策略应用商品交易的货币符号"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=987"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "987"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# CurrencySymbol-当前策略应用商品交易的货币符号

### CurrencySymbol-当前策略应用商品交易的货币符号 

```cpp
String CurrencySymbol()
```

**说明：**

> 当前策略应用商品交易的货币符号，如果该商品为不可交易品种，返回无效值，支持bar回溯。<br>
> 深圳证券交易所A股交易货币为人民币，因此其CurrencySymbol等于"￥"；<br>
> 深圳证券交易所B股交易货币为港币，因此其CurrencySymbol等于"HK$"；<br>
> 芝加哥商业交易所E-MINI交易货币为美元，因此其CurrencySymbol等于"$"；<br>
> 上海证券交易所上证指数为不可交易品种，因此其CurrencySymbol为无效值。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 前策略应用商品交易的货币符号 |

**示例：**

```cpp
Events
    OnReady()
    {
        Print("CurrencySymbol:" + Text(CurrencySymbol()));
    }
```
