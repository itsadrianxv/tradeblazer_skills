---
title: "\"background-color\"-设置Button背景颜色"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2681"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2681"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# "background-color"-设置Button背景颜色

### 4.31 "background-color"-设置Button背景颜色

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||

- 属性名 "background-color"

| 参数  | 类型   | 说明   |
| ----- | ------ | ------ |
| value | Integer | -1表示无背景颜色 |

- 示例

~~~CPP

Vars
    //此处添加变量
    Plot plt;
Events
    Oninit()
    {
        plt.setOption("Button","background-color",-1);
    }
    onBar(ArrayRef<Integer> indexs)
    { 
        plt.Button("EventName","Button",High,"");
    }
~~~
