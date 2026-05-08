---
title: "BigPointValue-当前策略应用商品数据的一个整数点的价值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=985"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "985"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# BigPointValue-当前策略应用商品数据的一个整数点的价值

### BigPointValue-当前策略应用商品数据的一个整数点的价值 

```cpp
Numeric BigPointValue()
```

**说明：**

> 当前策略应用商品数据的一个整数点的价值，默认值为1，支持bar回溯。<br>
> 深圳证券交易所A股一个点的价值都为1人民币，因此其BigPointValue等于1；<br>
> 郑州期货交易所期货品种一个点的价值为1人民币，因此其BigPointValue等于1；<br>
> 香港联交所恒指期货一个点的价值为50港币，因此其BigPointValue等于50；<br>
> 芝加哥商业交易所E-MINI一个点的价值为50美元，因此其BigPointValue等于50；<br>
> 上海证券交易所上证指数为不可交易品种，因此其BigPointValue也等于1。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 当前策略应用商品数据的一个整数点的价值 |

**示例：**

```cpp
Events
    OnReady()
    {
        Print("BigPointValue:" + Text(BigPointValue()));
    }
```
