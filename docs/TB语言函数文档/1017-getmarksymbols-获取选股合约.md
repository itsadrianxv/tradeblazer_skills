---
title: "GetMarkSymbols-获取选股合约"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1017"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1017"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetMarkSymbols-获取选股合约

### GetMarkSymbols-获取选股合约 

```cpp
void GetMarkSymbols(ArrayRef<String> symbols)
```

**说明：**

> 获取选股合约。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbols | ArrayRef&lt;string&gt; | 合约代码集合 |

**返回值：** 无

**示例：**

```cpp
Events
    OnReady()
    {
        Array<String> symbols;
        GetMarkSymbols(symbols);
        Print("GetMarkSymbols:" + TextArray(symbols));
        MarkSymbol();
        ArrayClear(symbols);
        GetMarkSymbols(symbols);
        Print("GetMarkSymbols:" + TextArray(symbols));
    }
```
