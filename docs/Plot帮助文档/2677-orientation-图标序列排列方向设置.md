---
title: "\"orientation\"-图标序列排列方向设置"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2677"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2677"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# "orientation"-图标序列排列方向设置

### 4.27 "orientation"-图标序列排列方向设置

-  应用版本

| 软件版本 | 版本号 | 支持 | 说明 |
| ------ | ---- | -----------| ---|
| TBLeader | 1.0.0.0 | ✔ ||
| TBQuant3 | 3.x.x.x | ✔ ||
| TBQuant | 1.x.x.x | ✔ ||

- 属性名 "vertical-alignment"

- 说明 
    默认排列方式为对齐方向，当图标序列输出指定了水平方向对齐又指定了竖直方向对其时，要确定一个排序方向

| 参数  | 类型   | 说明   |
| ----- | ------ | ------ |
| 0 | Integer | 水平方向排列 |
| 1 | Integer | 竖直方向排列 |

- 示例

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
            plt.setOption("Icon","orientation",0);
            plt.setOption("Icon","horizontal-alignment",0);
            Plt.icon("Icon", High, "xinghao,xinghao,xinghao");
            
        }
        Else
        {
            plt.setOption("Icon","orientation",1);
            plt.setOption("Icon","vertical-alignment",2);
            Plt.icon("Icon", High, "xinghao,xinghao");
            
        }
    }
~~~
