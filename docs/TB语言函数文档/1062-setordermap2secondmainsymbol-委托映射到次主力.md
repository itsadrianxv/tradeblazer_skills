---
title: "SetOrderMap2SecondMainSymbol-委托映射到次主力"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1062"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1062"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetOrderMap2SecondMainSymbol-委托映射到次主力

### SetOrderMap2SecondMainSymbol-委托映射到次主力

```cpp
Bool SetOrderMap2SecondMainSymbol()
```

**说明：**

> 委托映射到次主力。

**参数：**无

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
        //委托映射到主力
        ret = SetOrderMap2SecondMainSymbol();
        Print("SetOrderMap2SecondMainSymbol:" + IIFString(ret, "True", "False"));
        ArrayClear(symbols);
        //获取数据源委托映射合约
        ret = GetLayerOrderMapSymbols(symbols);
        Print("GetLayerOrderMapSymbols:" + IIFString(ret, "True", "False") + "," + TextArray(symbols));
    }
```
