---
title: "\"horizontal-alignment\"-水平方向对齐"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2675"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2675"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# "horizontal-alignment"-水平方向对齐

### 4.25 "horizontal-alignment"-水平方向对齐

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||

- 属性名 "horizontal-alignment"

| 参数  | 类型   | 说明   |
| ----- | ------ | ------ |
| 0 | Integer | 左对齐 |
| 1 | Integer | 居中对齐 |
| 2 | Integer | 右对齐 |

- 设置图标水平对齐方式
~~~CPP
Vars
    //此处添加变量
    Plot plt;

Events
    //Bar更新事件函数，参数indexs表示变化的数据源图层ID数组
    OnBar(ArrayRef<Integer> indexs)
    { 
         
        if(Close > Open)
        {
            plt.setOption("Icon","horizontal-alignment",0);
            Plt.icon("Icon", High, "xinghao");
            
        }
        Else
        {
            plt.setOption("Icon","horizontal-alignment",2);
            Plt.icon("Icon", Low, "xinghao");
            
        }
    }
~~~

- 设置文本水平对齐方式
~~~CPP
Vars
    //此处添加变量
    Plot plt;

Events
    //Bar更新事件函数，参数indexs表示变化的数据源图层ID数组
    OnBar(ArrayRef<Integer> indexs)
    { 
         
        if(Close > Open)
        {
            plt.setOption("Text","horizontal-alignment",0);
            Plt.Text("Text", High, "xinghao");
            
        }
        Else
        {
            plt.setOption("Text","horizontal-alignment",2);
            Plt.Text("Text", Low, "xinghao");
            
        }
    }
~~~

- 设置button水平对齐方式
~~~CPP
Vars
    //此处添加变量
    Plot plt;

Events
    //Bar更新事件函数，参数indexs表示变化的数据源图层ID数组
    OnBar(ArrayRef<Integer> indexs)
    { 
         
        if(Close > Open)
        {
            plt.setOption("Button","horizontal-alignment",0);
            Plt.button("EvetName","Button", High, "xinghao");
            
        }
        Else
        {
            plt.setOption("Button","horizontal-alignment",2);
            Plt.button("EvetName","Button", Low, "xinghao");
            
        }
    }
~~~
