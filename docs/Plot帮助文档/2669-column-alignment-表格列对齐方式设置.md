---
title: "\"column-alignment\"-表格列对齐方式设置"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2669"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2669"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# "column-alignment"-表格列对齐方式设置

### 4.19 "column-alignment"-表格列对齐方式设置

- 属性名  "column-alignment"
- 属性值  支持 left, right, center 三种对齐方式

| 参数  | 类型   | 说明       |
| ----- | ------ | ---------- |
| value | String | 列对齐方式 |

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
        plt.setOption("table","column-alignment","时间=center");//列居中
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
