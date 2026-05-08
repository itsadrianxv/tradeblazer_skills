---
title: "\"x-key-title\"-表格关键列标题设置"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2663"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2663"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# "x-key-title"-表格关键列标题设置

### 4.13 "x-key-title"-表格关键列标题设置

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||

- 属性名  "x-key-title"

| 参数  | 类型   | 说明       |
| ----- | ------ | ---------- |
| value | String | 关键列标题 |

```cpp
Vars
	Plot plt;
Events
	OnReady()
	{		
		plt.figure();
        plt.setOption("table","x-key-title","合约属性");//设置关键列标题
        String tm = DateTimeToString(CurrentDate());
		plt.table("table",tm,Symbol(),"代码");
		plt.table("table",tm,SymbolName(),"名称");
		plt.table("table",tm,ExchangeName(),"交易所名称");
		plt.table("table",tm,ExchangeCode(),"交易所代码");
		If(Category==Enum_CategoryFutures)
		{
			plt.table("table",tm,SymbolType()+"."+ExchangeCode(),"品种");
		}	
	}    

```
