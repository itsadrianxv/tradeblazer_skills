---
title: "“column-font”/\"column-font-size\"-表格列字体设置"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2673"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2673"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# “column-font”/"column-font-size"-表格列字体设置

### 4.23 “column-font”/"column-font-size"-表格列字体设置

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||

- 属性名  "column-font","column-font-size"
- 属性值 16进制颜色编号

| 参数  | 类型   | 说明     |
| ----- | ------ | -------- |
| value | String | 字体信息 |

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
         plt.setOption("table","column-font","时间=Microsoft YaHei, 8");//字体设置
         plt.setOption("table","column-font-size","最新=12");//字号设置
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
