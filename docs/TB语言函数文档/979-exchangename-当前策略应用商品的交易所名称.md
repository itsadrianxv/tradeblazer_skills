---
title: "ExchangeName-当前策略应用商品的交易所名称"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=979"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "979"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ExchangeName-当前策略应用商品的交易所名称

### ExchangeName-当前策略应用商品的交易所名称 

```cpp
String ExchangeName()
```

**说明：**

> 当前策略应用商品的交易所名称，支持bar回溯。<br>
> 深圳证券交易所下商品的ExchangeName等于" 深圳证券交易所"；<br>
> 芝加哥商业交易所下商品的ExchangeName等于" 芝加哥商业交易所"。 

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 当前策略应用商品的交易所名称 |

**示例：**

```cpp
Events
    OnReady()
    {
        Print("ExchangeName:" + ExchangeName());
    }
```
