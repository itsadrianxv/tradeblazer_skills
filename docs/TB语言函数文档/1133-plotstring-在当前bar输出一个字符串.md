---
title: "PlotString-在当前Bar输出一个字符串"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1133"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1133"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# PlotString-在当前Bar输出一个字符串

void PlotString(String Name, String str, Numeric Locator=0, Integer Color=-1,Integer BarsBack=0)

在当前Bar输出一个字符串，输出的值用于在上层调用模块显示。

**参数**

|参数名|类型|说明|
|-|-|-|
|Name|String|输出值的名称，不区分大小写|
|str|String|输出值的字符串|
|Locator|Numeric|输出值的起始点|
|Color|Integer|输出值的显示颜色，默认表示使用属性设置框中的颜色|
|BarsBack|Integer|从当前BAR向前回溯的BAR数，默认值为当前BAR|

**返回值：无**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        //在bar的最高价位置输出一个字符串，并且显示为蓝色。 
        PlotString ("Bear Market","Bear Bear",high,blue);
    }
```
