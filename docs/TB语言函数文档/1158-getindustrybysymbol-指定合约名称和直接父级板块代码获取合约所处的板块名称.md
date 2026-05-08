---
title: "GetIndustryBySymbol-指定合约名称和直接父级板块代码获取合约所处的板块名称"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1158"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1158"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetIndustryBySymbol-指定合约名称和直接父级板块代码获取合约所处的板块名称

### GetIndustryBySymbol-指定合约名称和直接父级板块代码获取合约所处的板块名称 

```cpp
String GetIndustryBySymbol(String symbol,String id)
```

**说明：**

> 指定合约名称和直接父级板块代码获取合约所处的板块名称。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbol | String | 合约代码 |
| id     | String | 直接父级板块代码 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 合约板块名称 |

**示例：**

```cpp
Events
    Oninit()
    {
      String industry = GetIndustryBySymbol("600000.SSE", "F101007");
      Print("GetIndustryBySymbol:" + industry);
    }
```
