---
title: "RelativeSymbol-当前策略应用商品的关联代码"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=982"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "982"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# RelativeSymbol-当前策略应用商品的关联代码

### RelativeSymbol-当前策略应用商品的关联代码 

```cpp
String RelativeSymbol()
```

**说明：**

> 当前策略应用商品的关联代码，支持bar回溯。<br>
> 当前合约为000或888合约时，返回对应的主力合约商品代码；<br>
> 当前合约为普通期货合约时，返回空；<br>
> 期权合约返回对应的标的合约商品代码；<br>
> 股票类合约返回值为空。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 当前策略应用商品的关联代码 |

**示例：**

```cpp
Events
    OnReady()
    {
        Print("RelativeSymbol:" + RelativeSymbol());
    }
```
