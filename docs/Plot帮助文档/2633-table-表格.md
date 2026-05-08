---
title: "table-表格"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2633"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2633"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# table-表格

### 3.6 table-表格

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||

- 表格会覆盖当前画板输出

#### 3.6.1  数组输出

```cpp
plt.table(name, arr2D);
```
-  参数

| 参数  | 类型                                                         | 说明     |
| ----- | ------------------------------------------------------------ | -------- |
| name  | string                                                       | 表格名称 |
| arr2D | Array<Array\<Integer\>\>， Array<Array\<Numeric\>\>，Array<Array\<String\>\> | 表格内容 |

-  用例

```cpp
Vars
	Plot plt;
Events
	OnInit()
	{		
		plt.figure();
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

#### 3.6.2 单元格更新

```cpp
plt.table(name,column,value,row)
```

- 参数

| 参数  | 类型                  | 说明     |
| ----- | --------------------- | -------- |
| name  | string                | 表格名称 |
| column | String | 列关键字 |
| value | Numeric\String\Integer | 单元格的值 |
| row | Numeric\String\Integer | 行关键字 |

-  用例

```cpp
Vars
	Plot plt;
Events
	OnInit()
	{
		plt.figure();		
	}
	OnBar(ArrayRef<Integer> indexs)
	{
         String tm = DateTimeToString(Date+Time);
		plt.table("table","开盘",Text(Open), tm);
		plt.table("table","高价",High,tm);
		plt.table("table","低价",IntPart(Low),tm);
         plt.table("table","收盘",IntPart(Close),tm);
	}

```

#### 3.6.3 DataFrame更新

```cpp
plt.table(name,df)
```

- 参数

| 参数 | 类型      | 说明          |
| ---- | --------- | ------------- |
| name | string    | 表格名称      |
| df   | DataFrame | dataFrame数据 |

- 用例

```cpp
Vars
	Plot plt;
	Global DataFrame df;
Events
	OnInit()
	{
        Array<Numeric> arr1;
        Array<String> arr2;
        df.insert("开盘", arr1);
        df.insert("高价", arr2);
        df.insert("低价", arr1);
        df.insert("收盘", arr1);
		plt.figure();
        plt.setOption("table","x-key-title","时间");		
	}
	OnBar(ArrayRef<Integer> indexs)
	{
        if(QuoteStatus == Enum_QuoteStatus_RealTime){
            return;
        }
        df.setLoc(Text(Date+Time), Open, Text(high), IntPart(low), close);
        if(BarStatus == 2){
             plt.table("table", df);
        }
	}

```
