---
title: "ExchangeCode-当前策略应用商品的交易所编码"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=978"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "978"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ExchangeCode-当前策略应用商品的交易所编码

### ExchangeCode-当前策略应用商品的交易所编码 

```cpp
String ExchangeCode()
```

**说明：**

> 当前策略应用商品的交易所编码，支持bar回溯。<br>
> 深圳证券交易所下商品的ExchangeCode等于"SZSE"；<br>
> 芝加哥商业交易所下商品的ExchangeCode等于"CME"。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 当前策略应用商品的交易所编码 |

**示例：**

```cpp
Events
    OnReady()
    {
        Print("ExchangeCode:" + ExchangeCode());
    }
```
