---
title: "HideChart-隐藏当前指标加载图表"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=3125"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "3125"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# HideChart-隐藏当前指标加载图表

```cpp
void HideChart();
```

**变更记录：**

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.3.62 | ✔ ||
| TBQuant3 | 3.2.39 | ✔ ||
| TBQuant | 1.x.x.x | ❌ ||

**说明：**

> 1.隐藏当前指标加载窗口，指标设置为主图时，隐藏主图不影响幅图显示，设置为幅图时，隐藏当前策略幅图不影响主图和其他策略或figure幅图显示 
> 2.与Hide函数区别，Hide函数会隐藏当前加载图层的所有窗口(主图和幅图)
> 3.与HIdeKline函数区别，HideKline仅仅隐藏k线，对窗口没有影响

**参数：**

无

**返回值：**无

**示例：**

```cpp
Vars
    plot plt;
Events
    OnInit()
    {
        HideChart();
        plt.figure(0);
    }
    OnBar(ArrayRef<Integer> indexs)
    {
        PlotNumeric("Test",CLOSE);
        plt.line("pTest",High);
    }

```
