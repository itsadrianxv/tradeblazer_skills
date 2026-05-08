---
title: "GetIndustryBySymbolAndId-获取合约所属该板块下的板块信息"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=3134"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "3134"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetIndustryBySymbolAndId-获取合约所属该板块下的板块信息

```
void GetIndustryBySymbolAndId(String symbol,String id , ArrayRef<String> IndustryIds, ArrayRef<String> IndustryName);
```

**变更记录：**

| 版本 | 版本号 | 操作 | 说明 |
| ---- | ---- | ---- | ---- |
| TBQuant|v1.x.x.x | 不支持 ||
| TBLeader|v1.30.67 | 添加 ||
| TBQuant3|v3.2.42 | 添加 ||

**说明：**

> 指定合约代码和板块id获取合约所属该板块下的板块信息

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| symbol   | String | 合约代码 |
| Id | String | 板块代码 |
| IndustryIds | ArrayRef<String> | [出参]板块代码集合 |
| IndustryName | ArrayRef<String> | [出参]板块名称集合 |

**返回值：**无

**示例：**

```
Events
    Oninit()
    {
		Array<String> indid;
        Array<String> indName;
        GetIndustryBySymbolAndId(Symbol,"T111",indid,indName);
        
        Print("indid:");
        Print(TextArray(indid));
        Print("indName:");
        Print(TextArray(indName));
    }
```
