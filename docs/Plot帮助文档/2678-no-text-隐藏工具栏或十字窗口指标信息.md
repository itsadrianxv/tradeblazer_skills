---
title: "\"no-text\"-隐藏工具栏或十字窗口指标信息"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2678"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2678"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# "no-text"-隐藏工具栏或十字窗口指标信息

### 4.28 "no-text"-隐藏工具栏或十字窗口指标信息

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✖ ||

- 属性名 "no-text"

| 参数  | 类型   | 说明   |
| ----- | ------ | ------ |
| True | Bool | 隐藏工具栏或十字窗口指标信息 |
| False | Bool | 输出工具栏或十字窗口指标信息 |

- 示例

~~~CPP
Vars
    //此处添加变量
    Plot plt;
Events
    Oninit()
    {
        plt.setOption("H","no-text",true);
        
    }
    onBar(ArrayRef<Integer> indexs)
    { 
        Plt.line("H",High);
    }
~~~
