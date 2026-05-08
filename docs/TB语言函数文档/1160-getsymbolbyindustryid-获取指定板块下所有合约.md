---
title: "GetSymbolByIndustryId-获取指定板块下所有合约"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1160"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1160"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetSymbolByIndustryId-获取指定板块下所有合约

### GetSymbolByIndustryId-获取指定板块下所有合约 

```cpp
void GetSymbolByIndustryId(String id, ArrayRef<String> symbols )
```

**变更记录：**

| 版本 | 操作 | 说明 |
| ---- | ---- | ---- |
| TBQuantV1.3.5.4 | 添加 ||
| 智大领峰V1.0.0.0 | 添加 ||

**说明：**

> 获取指定板块下所有合约。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| id   | String | 板块代码 |
| symbols | ArrayRef<String> | 保存查询板块下所有的合约代码 |

**返回值：**无

**示例：**

```cpp
	Events
		Oninit()
		{
			Array<string> symbols;
			GetSymbolByIndustryId("F101007",symbols);     //智大领峰版本用"T1010180001"
			Print("symbols="+TextArray(symbols));
		}

```
