---
title: "PlotBool-在当前Bar输出一个布尔值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1121"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1121"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# PlotBool-在当前Bar输出一个布尔值

### PlotBool-在当前Bar输出一个布尔值 

```cpp
void PlotBool(String Name,Bool bPlot,Numeric Locator=0,Integer Color=-1,Integer BarsBack=0)
```

**说明：**

> 在当前Bar输出一个布尔值，输出的值用于在上层调用模块显示。 

**参数：**

| 参数名   | 类型    | 说明                                                         |
| -------- | ------- | ------------------------------------------------------------ |
| Name     | String  | 输出值的名称，不区分大小写                                   |
| bPlot    | Bool    | 输出的布尔值                                                 |
| Locator  | Numeric | 输出值的定位点                                               |
| Color    | Integer | 输出值的显示<a href="/helper?product_id=999&search=颜色&type=search" target=_blank>颜色</a>，默认表示使用属性设置框中的颜色 |
| BarsBack | Integer | 从当前Bar向前回溯的Bar数，默认值为当前Bar                    |

**返回值：** 无

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        PlotBool("Close > AvgPrice", Close > AvgPrice, High);
    }
```

<a href="/helper?product_id=999&search=[案例：输出到k线图表]&type=search" target=_blank>[案例：输出到k线图表]</a>
