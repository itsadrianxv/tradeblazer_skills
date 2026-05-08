---
title: "Commentary-在当前Bar添加一行注释信息"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1120"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1120"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Commentary-在当前Bar添加一行注释信息

### Commentary-在当前Bar添加一行注释信息 

```cpp
void Commentary(String strTip)
```

**说明：**

> 在k线图表当前Bar添加一行注释信息。<br>
> 作为系统调试的辅助工具，在图表中双击鼠标显示十字线，左上角显示该十字线对应的Bar信息，在其中察看注释信息。

**参数：**

| 参数名 | 类型   | 说明     |
| ------ | ------ | -------- |
| strTip | String | 提示信息 |

**返回值：** 无

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Commentary("平均价格:" + Text(AvgPrice()));
    }
```
