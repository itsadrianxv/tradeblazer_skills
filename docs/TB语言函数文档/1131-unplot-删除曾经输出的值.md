---
title: "Unplot-删除曾经输出的值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1131"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1131"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Unplot-删除曾经输出的值

### Unplot-删除曾经输出的值 

```cpp
void Unplot(String Name,Integer BarsBack =0)
```

**说明：**

> 删除曾经输出的值，删除从当前Bar回溯BarsBack个Bar上曾经用PlotBool、PlotNumeric和PlotString输出的所有值，设置该Bar上Name对应的所有值无效。 

**参数：**

| 参数名   | 类型    | 说明                                                      |
| -------- | ------- | --------------------------------------------------------- |
| Name     | String  | 要删除输出值的名称，不区分大小写                          |
| BarsBack | Integer | 从当前Bar向前回溯的Bar数，默认值为删除当前Bar曾经输出的值 |

**返回值：** 无

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        PlotAuto("Close",Close,High,YELLOW,Enum_Line,Enum_Solid,Enum_2Pix);
        Numeric val = GetPlotNumericValue(FormulaName, "Close");
        Print("GetPlotNumericValue:" + Text(val));
        Unplot("Close");
        val = GetPlotNumericValue(FormulaName, "Close");
        Print("GetPlotNumericValue:" + Text(val));
    }
```
