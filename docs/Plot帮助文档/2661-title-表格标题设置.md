---
title: "\"title\"-表格标题设置"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2661"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2661"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# "title"-表格标题设置

### 4.11 "title"-表格标题设置

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||

- 属性名  "title"
- 属性值

| 属性值 | 类型    | 说明            | 应用场景                  |
| ------ | ------- | --------------- | ------------------------- |
| value  | Integer | 绘图起始bar大小 | 从绘图起始bar开始绘图有效 |

| 参数  | 类型   | 说明                       |
| ----- | ------ | -------------------------- |
| value | String | 标题名称（支持富文本格式） |

- 普通标题

```cpp
Vars
	Plot plt;
Events
	OnInit()
	{		
		plt.figure();
		plt.setOption("table", "title", "普通标题");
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

- 富文本标题

```cpp
Vars
	Plot plt;
Events
	OnInit()
	{		
		plt.figure();
		plt.setOption("table", "title", "<p align=left><font color=#FFFF00>富文本标题</font></p>");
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
