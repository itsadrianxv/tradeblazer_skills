---
title: "SetOrderMap2AppointedSymbol-委托映射到指定合约"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1051"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1051"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetOrderMap2AppointedSymbol-委托映射到指定合约

### SetOrderMap2AppointedSymbol-委托映射到指定合约 

```cpp
Bool SetOrderMap2AppointedSymbol(Array<String> symbols, Array<Numeric> multiples)
```

**说明：**

> 委托映射到指定合约。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbols   | Array&lt;string&gt;  | 映射合约 |
| multiples | Array&lt;Numeric&gt; | 倍数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示成功，False表示失败 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<String> symbols;
        //获取数据源委托映射合约
        Bool ret = GetLayerOrderMapSymbols(symbols);
        Print("GetLayerOrderMapSymbols:" + IIFString(ret, "True", "False") + "," + TextArray(symbols));
        //委托映射到指定合约，数据源合约和指定合约交易所相同
        ret = SetOrderMap2AppointedSymbol(["cu888.SHFE", "ag888.SHFE"], [1.0, 2.0]);
        Print("SetOrderMap2AppointedSymbol:" + IIFString(ret, "True", "False"));
        ArrayClear(symbols);
        //获取数据源委托映射合约
        ret = GetLayerOrderMapSymbols(symbols);
        Print("GetLayerOrderMapSymbols:" + IIFString(ret, "True", "False") + "," + TextArray(symbols));
    }
```
