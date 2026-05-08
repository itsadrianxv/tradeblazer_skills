---
title: "GetDicSymbolDescription-基础数据标的描述信息获取"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=450"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "450"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetDicSymbolDescription-基础数据标的描述信息获取

### GetDicSymbolDescription-基础数据标的描述信息获取

```cpp
String GetDicSymbolDescription(String symbol)
```

**说明：**

> 获取基础数据标的的描述信息。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbol | String | 关联标的 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 基础数据标的的描述信息 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<String> symbols;
        GetDicSymbols("TB_INDUSTRY", symbols);
        Print("GetDicSymbols:" + TextArray(symbols));
        Integer i;
        For i = 0 To GetArraySize(symbols) - 1
        {
            String desc = GetDicSymbolDescription(symbols[i]);
            Print("GetDicSymbolDescription:" + desc);
        }
    }
```

<a href="/helper?product_id=999&search=[ 案例：获取基础数据关联信息 ] &type=search" target=_blank>[ 案例：获取基础数据关联信息 ] </a>
