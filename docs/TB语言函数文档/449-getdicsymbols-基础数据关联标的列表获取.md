---
title: "GetDicSymbols-基础数据关联标的列表获取"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=449"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "449"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetDicSymbols-基础数据关联标的列表获取

### GetDicSymbols-基础数据关联标的列表获取

```cpp
void GetDicSymbols(String name, ArrayRef<String> symbol)
```

**说明：**

> 获取基础数据关联标的列表。
GetDicXXX  在策略研究、策略优化时，须确保在oninit订阅或在var定义dic变量；
DeleteDicXXX,在策略研究、策略优化时不支持
SetDicXXX,在策略研究、策略优化时不支持

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| name   | String | 基础数据键名 |
| symbol | ArrayRef&lt;String&gt; | 关联标的列表 |

**返回值：**无

**示例：**

```cpp
Events
    OnInit()
    {
        Array<String> symbols;
        GetDicSymbols("TB_INDUSTRY", symbols);
        Print("GetDicSymbols:" + TextArray(symbols));
    }
```

<a href="/helper?product_id=999&search=[ 案例：获取基础数据关联信息 ] &type=search" target=_blank>[ 案例：获取基础数据关联信息 ] </a>
