---
title: "\"show-mode\"-设置输出模式"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2692"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2692"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# "show-mode"-设置输出模式

### 5.9 "show-mode"-设置输出模式

- 属性名 "show-mode"

| 参数  | 类型   | 说明   |
| ----- | ------ | ------ |
| "main" | String | 指标固定在主图输出，不受策略显示属性设置影响 |

- 固定输出到主图

~~~CPP
Vars
    //此处添加变量
    Plot plt;
Events
    Oninit()
    {
        plt.setOption("show-mode","main");
        
    }
    onBar(ArrayRef<Integer> indexs)
    { 
        Plt.line("H",High);
    }
~~~
