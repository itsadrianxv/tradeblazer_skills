---
title: "BidAskSize-当前策略应用商品数据的买卖盘个数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=997"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "997"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# BidAskSize-当前策略应用商品数据的买卖盘个数

### BidAskSize-当前策略应用商品数据的买卖盘个数 

```cpp
Integer BidAskSize()
```

**说明：**

> 当前策略应用商品数据的买卖盘个数，支持bar回溯。<br>
> 大连期货当前的买卖盘个数为1个，因此其BidAskSize等于1。 

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 当前策略应用商品数据的买卖盘个数 |

**示例：**

```cpp
Events
    OnReady()
    {
        Print("BidAskSize:" + Text(BidAskSize()));
    }
```
