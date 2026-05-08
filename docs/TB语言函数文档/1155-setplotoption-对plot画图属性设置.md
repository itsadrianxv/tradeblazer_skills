---
title: "setPlotOption-对Plot画图属性设置"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1155"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1155"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# setPlotOption-对Plot画图属性设置

### 45.7 setPlotOption-对Plot画图属性设置

```
void setPlotOption(String name,String option,String config)
void setPlotOption(String name,String option,Integer config)
void setPlotOption(String name,String option,Numeric config)
void setPlotOption(String name,String option,Bool config)
void setPlotOption(String name,String option,Array<String> config)
void setPlotOption(String name,String option,Array<Integer> config)
void setPlotOption(String name,String option,Array<Numeric> config)
void setPlotOption(String name,String option,Array<Bool> config)
```

**变更记录：**

| 版本 | 版本号 | 操作 | 说明 |
| ---- | ---- | ---- | ---- |
| TBLeader|v1.0.0.0 | 添加 ||
| TBQuant3|v3.0.0.0 | 添加 ||

**说明：**

> 对Plot画图属性设置,具体属性参考Plot帮助文档中setOption函数。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| name    | String | 指标名称，不区分大小写 |
| option | String | 属性名称 |
| config | String、Integer、Numeric、Bool、Array<String>、Array<Integer>、Array<Numeric>、Array<Bool>| 属性值 |

**返回值：**无

**示例：**

```
Params
	Numeric Length1(5);
	Numeric Length2(10);
	Numeric Length3(20); 
	Numeric Length4(30);
Vars
	Natural CodeProperty codePro;
Events
	OnReady()
	{
		Range[0:DataSourceSize() - 1]
		{
			GetProperty(codePro);
			setPlotOption("MA1", "begin-bar", Length1);
			setPlotOption("MA2", "begin-bar", Length2);
			setPlotOption("MA3", "begin-bar", Length3);
			setPlotOption("MA4", "begin-bar", Length4);
		}
	}
	
	OnBar(ArrayRef<Integer> indexs)
	{
		Range[0:DataSourceSize() - 1]
		{
			If(Length1 > 0)
			{
				PlotNumeric("MA1",AverageFC(Close,Length1));
			}
			If(Length2 > 0)
			{
				PlotNumeric("MA2",AverageFC(Close,Length2));
			}
			If(Length3 > 0)
			{
				PlotNumeric("MA3",AverageFC(Close,Length3));
			}
			If(Length4 > 0)
			{
				PlotNumeric("MA4",AverageFC(Close,Length4));
			}
		}
```
