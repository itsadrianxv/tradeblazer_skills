---
title: "PlotKline-在当前Bar输出一个K线"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1130"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1130"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# PlotKline-在当前Bar输出一个K线

### PlotKline-在当前Bar输出一个K线 

```cpp
void PlotKline (Numeric Open, Numeric High, Numeric Low, Numeric Close)
```

**说明：**

> 在当前Bar输出一个K线。

**参数：**

| 参数名 | 类型    | 说明                |
| ------ | ------- | ------------------- |
| Open   | Numeric | 输出K线的开盘价的值 |
| High   | Numeric | 输出K线的最高价的值 |
| Low    | Numeric | 输出K线的最低价的值 |
| Close  | Numeric | 输出K线的收盘价的值 |

**返回值：** 无

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        //在当前Bar输出一个K线
        PlotKline(Open * 1.5, high * 1.5, Low * 1.5, Close * 1.5);
    }
```
