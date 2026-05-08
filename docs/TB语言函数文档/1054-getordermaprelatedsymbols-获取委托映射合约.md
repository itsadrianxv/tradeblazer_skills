---
title: "GetOrderMapRelatedSymbols-获取委托映射合约"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1054"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1054"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetOrderMapRelatedSymbols-获取委托映射合约

### GetOrderMapRelatedSymbols-获取委托映射合约 

```cpp
Bool GetOrderMapRelatedSymbols(ArrayRef<String> symbols)
```

**说明：**

> 获取所有数据源的委托映射合约。 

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
        Array<String> symbols;
        //获取委托映射合约
        Bool ret = GetOrderMapRelatedSymbols(symbols);
        Print("GetOrderMapRelatedSymbols:" + IIFString(ret, "True", "False") + "," + TextArray(symbols));
    }
```
