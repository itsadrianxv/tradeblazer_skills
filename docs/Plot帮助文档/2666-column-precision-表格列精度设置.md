---
title: "\"column-precision\"-表格列精度设置"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2666"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2666"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# "column-precision"-表格列精度设置

### 4.16 "column-precision"-表格列精度设置

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||

- 属性名  "column-precision"
- 属性值  精度范围 -1 ~ 6，-1表示进行“万/亿” 缩进

| 参数  | 类型   | 说明       |
| ----- | ------ | ---------- |
| value | String | 列序号信息 |

```cpp
Vars
	Plot plt;
Events
	OnInit()
	{
		Array<String> titleX = ["开盘","高价","低价","最新","成交量","持仓金额"];		
		plt.figure();
		plt.setOption("table","x-key-title","时间");	
		plt.setOption("table","x-title",titleX);	
        plt.setOption("table","column-precision","开盘=2");
        plt.setOption("table","column-precision","高价=2");
        plt.setOption("table","column-precision","低价=2");
        plt.setOption("table","column-precision","最新=2");
        plt.setOption("table","column-precision","持仓金额=-1");//进行“万/亿”缩进
        plt.setOption("table","column-precision","时间=4");
	}
	OnBar(ArrayRef<Integer> indexs)
	{
         Array<Array<Numeric>> tableData;
		tableData[0][0] = Open;
		tableData[0][1] = High;
		tableData[0][2] = Low;
		tableData[0][3] = Close;
		tableData[0][4] = Vol;
		tableData[0][5] = TurnOver;
		tableData[0][6] = Date+time;
		plt.table("table",tableData, 6);
	}
```
