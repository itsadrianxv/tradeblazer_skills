---
title: "ployline-画折线"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2647"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2647"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# ployline-画折线

### 3.20  ployline-画折线

- 应用版本

| 软件版本 | 版本号   | 支持 | 说明 |
| -------- | -------- | ---- | ---- |
| TBLeader | 1.0.0.0  | ✔    |      |
| TBQuant  | 所有版本 | ✖    |      |

- 输出

```cpp
plt.ployline(name, x-axis,y-axis, dotSeq, cover);
plt.ployline(name, y-axis, dotSeq, cover);
```

- 参数

| 参数   | 类型    | 说明                      |
| ------ | ------- | ------------------------- |
| name   | String  | 线形名称                  |
| X-axis | Numeric | X轴坐标点                 |
| Y-axis | Numeric | y轴坐标点                 |
| dotSeq | Integer | 点序号（0为绘线起始序号,连接各个点形成折线段，为0时重新开始连接） |
| cover  | Bool    | 是否覆盖上次相同序号点，默认为覆盖，设置为不覆盖时允许相同x轴输出多个值  |

- 示例1

```cpp
Vars
    Plot plt;
Events
    OnInit()
    {
 
        plt.setOption("line", "color", Color2);
        plt.setOption("line", "width", Enum_3Pix);
    }

    OnBar(ArrayRef<Integer> indexs)
    {
       if(close > open){
            plt.ployline("line", Close, 0, true);
       }
       else {
            plt.ployline("line", Close, 1, true);
       }
    }
```

- 示例2

```cpp
Vars
    Plot plt;
Events
    OnInit()
    {
        plt.setOption("ploy","width",Enum_5Pix);
        plt.setOption("ploy","color",Red);
    }

    OnBar(ArrayRef<Integer> indexs)
    {
        plt.ployline("ploy",close,0);
        plt.ployline("ploy",high,1,false);
    }
```

- 示例3

```cpp
Vars
    Plot plt;
Events
    OnInit()
    {
        
        plt.setOption("line", "expand-type",1); //1:前延长线,2:后延长线,3:两端延长
        plt.setOption("line", "color", Color1);
    }

    OnBar(ArrayRef<Integer> indexs)
    {
         if(CurrentBar == BarCount - 100)
        {
            plt.ployline("line", Close, 0);
        }
        else if(CurrentBar == BarCount - 50)
        {
            plt.ployline("line", high, 1);
            Print(Text(Date+Time));
        }
        Else if(BarStatus == 2)
        {
            plt.ployline("line", Close, 2);
        }
    }
```entBar == 550){
            plt2.ployline("line3", Close, 2);
       }
    }

```
