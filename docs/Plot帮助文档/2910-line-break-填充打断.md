---
title: " “line-break”-填充打断"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2910"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2910"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

#  “line-break”-填充打断

### 3.22 “line-break”-填充打断

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 所有版本 | ✖ ||

-  属性名： "line-break"

-  属性表

| 属性值 | 类型 | 说明         | 应用场景 |
| ------ | ---- | ------------ | -------------- |
| true   | bool | 填充打断   | 当前点与前面点之间不连续        |

- 示例

```cpp
Vars
    Plot plt;
    Series<Bool> CR;
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Numeric Ma5 = AverageFC(Close,5);
        Numeric Ma10 = AverageFC(Close,10); 
        CR = Ma5 > Ma10;
        IF(CR != CR[1])
        {
            plt.setOption("fillRgn","line-break",True); 
        }
        if(CR)
        {
            plt.setOption("fillRgn","color",Blue); 
            plt.fillRgn("fillRgn",Ma5 > Ma10,High,High + High*0.01);
        }
        Else
        {
            plt.setOption("fillRgn","color",Red);
            plt.fillRgn("fillRgn",Ma5 < Ma10,low,low - low*0.01);
        }
    }
```
