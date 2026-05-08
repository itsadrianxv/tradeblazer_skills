---
title: "PlotAuto-PlotBool函数的扩展函数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1123"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1123"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# PlotAuto-PlotBool函数的扩展函数

### PlotAuto-PlotBool函数的扩展函数 

```cpp
void PlotAuto(String strName, Bool bVal, Numeric dLocator = 0, Integer lColor = -1, Integer lIconType = -1, Integer lBack = 0)
```

**说明：**

> PlotBool函数的扩展函数。

**参数：**

| 参数名    | 类型    | 说明                                                         |
| --------- | ------- | ------------------------------------------------------------ |
| strName   | String  | 输出值的名称，不区分大小写                                   |
| bVal      | Bool    | 输出的值                                                     |
| dLocator  | Numeric | 输出值的起始点                                               |
| lColor    | Integer | 输出值的显示<a href="/helper?product_id=999&search=颜色&type=search" target=_blank>颜色</a>，默认表示使用属性设置框中的颜色 |
| lIconType | Integer | 输出值的显示图形，默认显示系统笑脸(当前字段保留，设置不生效)  |
| lBack     | Integer | 当前Bar向前回溯的Bar数，默认值为当前Bar                      |

**返回值：** 无

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        PlotAuto("Close > AvgPrice", Close > AvgPrice, High);
    }
```

<a href="/helper?product_id=999&search=[案例：输出到k线图表]&type=search" target=_blank>[案例：输出到k线图表]</a>
