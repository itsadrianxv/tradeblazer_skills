---
title: "GetLayerOrderMapSymbols-获取数据源委托映射合约"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1053"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1053"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetLayerOrderMapSymbols-获取数据源委托映射合约

### GetLayerOrderMapSymbols-获取数据源委托映射合约 

```cpp
Bool GetLayerOrderMapSymbols(ArrayRef<String> symbols)
```

**说明：**

> 获取当前数据源的委托映射合约。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbols | ArrayRef&lt;string&gt; | 合约映射集合 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示成功，False表示失败 |

**示例：**

```cpp
Events
    OnInit()
    {
        Range[0:DataCount-1]
        {
            Array<String> symbols;
            //获取数据源委托映射合约
            Bool ret = GetLayerOrderMapSymbols(symbols);
            Print("GetLayerOrderMapSymbols:" + IIFString(ret, "True", "False") + "," + TextArray(symbols));
        }
    }
```
