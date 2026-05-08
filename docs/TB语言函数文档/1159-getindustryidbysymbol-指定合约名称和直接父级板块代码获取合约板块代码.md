---
title: "GetIndustryIdBySymbol-指定合约名称和直接父级板块代码获取合约板块代码"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1159"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1159"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetIndustryIdBySymbol-指定合约名称和直接父级板块代码获取合约板块代码

### GetIndustryIdBySymbol-指定合约名称和直接父级板块代码获取合约板块代码 

```cpp
String GetIndustryIdBySymbol(String symbol,String parentId)
```

**说明：**

> 指定合约名称和直接父级板块代码获取合约板块代码。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbol   | String | 合约代码 |
| parentId | String | 直接父级板块代码 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 合约板块代码 |

**示例：**

```cpp
Events
    Oninit()
    {
      String industryId = GetIndustryIdBySymbol("600000.SSE", "F101007");
      Print("GetIndustryIdBySymbol:" + industryId);
    }
```
