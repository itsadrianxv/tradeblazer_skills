---
title: "“row-index”-表格行序号/固定行设置"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2674"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2674"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# “row-index”-表格行序号/固定行设置

### 4.24 “row-index”-表格行序号/固定行设置

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||

- 属性名  "row-index"

| 参数  | 类型   | 说明   |
| ----- | ------ | ------ |
| value | String | 行信息 |

```cpp
Vars
	Plot plt;
Events
	OnReady()
	{		
		plt.figure();
        plt.setOption("table","row-index","名称=0");//设置名称在第0行
        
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
