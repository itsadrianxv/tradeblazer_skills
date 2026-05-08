---
title: "\"title-font\"-表格标题字体设置"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2662"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2662"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# "title-font"-表格标题字体设置

### 4.12 "title-font"-表格标题字体设置

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||

- 属性名  "title-font"
- 属性值

| 参数  | 类型   | 说明         |
| ----- | ------ | ------------ |
| value | String | 标题字体样式 |



```cpp
Vars
	Plot plt;
Events
	OnInit()
	{		
		plt.figure();
		plt.setOption("table", "title", SymbolName);
		plt.setOption("table", "title-font", "Microsoft YaHei, 8");
	}
	OnBar(ArrayRef<Integer> indexs)
	{
         Array<Array<Integer>> tableData;
		tableData[0][0] = Open;
		tableData[0][1] = High;
		tableData[0][2] = Low;
		tableData[0][3] = Close;
		tableData[0][4] = Vol;
		tableData[0][5] = OpenInt;
		tableData[0][6] = Date+time;
		plt.table("table",tableData);
	}
```
