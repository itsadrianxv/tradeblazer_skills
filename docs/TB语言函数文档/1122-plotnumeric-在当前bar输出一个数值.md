---
title: "PlotNumeric-在当前Bar输出一个数值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1122"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1122"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# PlotNumeric-在当前Bar输出一个数值

### PlotNumeric-在当前Bar输出一个数值 

```cpp
void PlotNumeric(String Name,Numeric Number,Numeric Locator=0, Integer Color=-1,Integer BarsBack=0)
```

**说明：**

> 在当前Bar输出一个数值，输出的值用于在上层调用模块显示。 

**参数：**

| 参数名   | 类型    | 说明                                                         |
| -------- | ------- | ------------------------------------------------------------ |
| Name     | String  | 输出值的名称，不区分大小写                                   |
| Number   | Numeric | 输出的数值                                                   |
| Locator  | Numeric | 输出值的起始点                                               |
| Color    | Integer | 输出值的显示<a href="/helper?product_id=999&search=颜色&type=search" target=_blank>颜色</a>，默认表示使用属性设置框中的颜色 |
| BarsBack | Integer | 从当前Bar向前回溯的Bar数，默认值为当前Bar                    |

**返回值：** 无

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        //输出开盘价与收盘价的连线。注意：公式输出线形选择柱状图
        PlotNumeric ("OpenToClose",open,close, Green);
    }
```

<a href="/helper?product_id=999&search=[案例：输出到k线图表]&type=search" target=_blank>[案例：输出到k线图表]</a>
