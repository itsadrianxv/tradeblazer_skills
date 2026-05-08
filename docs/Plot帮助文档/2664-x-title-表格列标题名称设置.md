---
title: "\"x-title\"-表格列标题名称设置"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2664"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2664"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# "x-title"-表格列标题名称设置

### 4.14 "x-title"-表格列标题名称设置

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||

- 属性名  "x-title"
- 属性值

| 参数  | 类型          | 说明       |
| ----- | ------------- | ---------- |
| value | Array<String> | 列标题数组 |

```cpp
Vars
	Plot plt;
Events
	OnInit()
	{
		Array<String> titleX = ["开盘","高价","低价","最新","成交量"];		
		plt.figure();
		plt.setOption("table","x-key-title","时间");	
		plt.setOption("table","x-title",titleX);	
	}
	OnBar(ArrayRef<Integer> indexs)
	{
         Array<Array<Numeric>> tableData;
		tableData[0][0] = Open;
		tableData[0][1] = High;
		tableData[0][2] = Low;
		tableData[0][3] = Close;
		tableData[0][4] = Vol;
		tableData[0][5] = Date+time;
		plt.table("table",tableData, 5);
	}
```
