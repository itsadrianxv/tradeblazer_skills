---
title: " \"column-sort\"-表格列排序设置"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2667"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2667"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

#  "column-sort"-表格列排序设置

### 4.17 "column-sort"-表格列排序设置

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||

- 属性名  "column-sort"
- 属性值  asc表示升序，desc表示降序

| 参数  | 类型   | 说明       |
| ----- | ------ | ---------- |
| value | String | 列序号信息 |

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
        plt.setOption("table","column-sort","时间=desc");//按时间列降序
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
