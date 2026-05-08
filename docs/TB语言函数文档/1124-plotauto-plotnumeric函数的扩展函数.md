---
title: "PlotAuto-PlotNumeric函数的扩展函数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1124"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1124"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# PlotAuto-PlotNumeric函数的扩展函数

### PlotAuto-PlotNumeric函数的扩展函数 

```cpp
void PlotAuto(String strName, Numeric dVal, Numeric dLocator = 0,    Integer lColor = -1, Integer lLineType = -1, Integer lLineStyle = -1, Integer lLineWidth = -1,Integer lBack = 0)
```

**说明：**

> PlotNumeric函数的扩展函数。

**参数：**

| 参数名     | 类型    | 说明                                                         |
| ---------- | ------- | ------------------------------------------------------------ |
| strName    | String  | 输出值的名称，不区分大小写                                   |
| dVal       | Numeric | 输出的值                                                     |
| dLocator   | Numeric | 输出值的定位点                                               |
| lColor     | Integer | 输出值的显示<a href="/helper?product_id=999&search=颜色&type=search" target=_blank>颜色</a>，默认表示使用属性设置框中的颜色 |
| lLineType  | Integer | 设定<a href="/helper?product_id=999&search=画线类型&type=search" target=_blank>画线类型</a>，如：Enum_Dot、 Enum_Line、 Enum_Bar、Enum_Cross，默认为属性框中设定 |
| lLineStyle | Integer | 设定<a href="/helper?product_id=999&search=画线风格&type=search" target=_blank>画线风格</a> ，如：Enum_Solid、Enum_Dash、Enum_Broken、Enum_Dash_Dot，默认为属性框中设定 |
| lLineWidth | Integer | 设定<a href="/helper?product_id=999&search=画线线宽&type=search" target=_blank>画线线宽</a>，如：Enum_1Pix、Enum_2Pix、Enum_3Pix、Enum_4Pix、Enum_5Pix、Enum_6Pix、Enum_7Pix，默认为属性框中设定 |
| lBack      | Integer | 当前Bar向前回溯的Bar数，默认值为当前Bar                      |

**返回值：** 无

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        PlotAuto("OpenToClose",open,close,Blue,Enum_Line,Enum_Solid,Enum_2Pix);
    }
```

<a href="/helper?product_id=999&search=[案例：输出到k线图表]&type=search" target=_blank>[案例：输出到k线图表]</a>
