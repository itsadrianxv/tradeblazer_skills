---
title: "CurrencyName-当前策略应用商品交易的货币名称"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=988"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "988"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# CurrencyName-当前策略应用商品交易的货币名称

### CurrencyName-当前策略应用商品交易的货币名称 

```cpp
String CurrencyName()
```

**说明：**

> 当前策略应用商品交易的货币名称，如果该商品为不可交易品种，返回无效值，支持bar回溯。<br>
> 深圳证券交易所A股交易货币为人民币，因此其CurrencyName等于"人民币"；<br>
> 深圳证券交易所B股交易货币为港币，因此其CurrencyName等于"港币"；<br>
> 芝加哥商业交易所E-MINI交易货币为美元，因此其CurrencyName等于"美元"；<br>
> 上海证券交易所上证指数为不可交易品种，因此其CurrencyName为无效值。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 当前策略应用商品交易的货币名称 |

**示例：**

```cpp
Events
    OnReady()
    {
        Print("CurrencyName:" + Text(CurrencyName()));
    }
```
