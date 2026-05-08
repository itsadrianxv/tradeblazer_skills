---
title: "\"border-size\"-设置Button边框"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2680"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2680"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# "border-size"-设置Button边框

### 4.30 "border-size"-设置Button边框

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||

- 属性名 "border-size"

| 参数  | 类型   | 说明   |
| ----- | ------ | ------ |
| value | Integer | 0表示边框 |

- 示例

~~~CPP

Vars
    //此处添加变量
    Plot plt;
Events
    Oninit()
    {
        plt.setOption("Button","border-size",0);
    }
    onBar(ArrayRef<Integer> indexs)
    { 
        plt.Button("EventName","Button",High,"");
    }
~~~
