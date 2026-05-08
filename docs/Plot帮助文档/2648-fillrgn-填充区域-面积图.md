---
title: "fillRgn-填充区域,面积图"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=Plot帮助文档&content_id=2648"
product_id: "991"
keyword: "Plot帮助文档"
content_id: "2648"
downloaded_at: "2026-05-07T09:09:05.695Z"
---

# fillRgn-填充区域,面积图

### 3.21  fillRgn-填充区域,面积图

- 应用版本

| 软件版本 | 版本号   | 支持 | 说明 |
| -------- | -------- | ---- | ---- |
| TBLeader | 1.0.0.0  | ✔    |      |
| TBQuant  | 所有版本 | ✖    |      |

- 3.21.1 输出

```cpp
plt.fillRgn(name,cond,value1,value2);
```

- 参数

| 参数   | 类型    | 说明                      |
| ------ | ------- | ------------------------- |
| name   | String  | 名称                  |
| cond   | Bool    | 区域填充条件,True表示填充，False表示不填充            |
| value1 | Numeric | 填充区域边界值1,InvalidNumeric表示向下填充             |
| value2 | Numeric | 填充区域边界值2,InvalidNumeric表示向上填充 |

- 示例

```cpp
Vars
    Plot plt;
Events
    OnInit()
    {
        plt.setOption("fillRgn","color",Blue); //设置区域填充颜色
    }
    OnBar(ArrayRef<Integer> indexs)
    {
        Numeric Ma5 = AverageFC(Close,5);
        Numeric Ma10 = AverageFC(Close,10); 
        plt.line("MA5",Ma5);
        plt.line("MA10",Ma10);
        plt.fillRgn("fillRgn",Ma5 > Ma10,Ma5,Ma10);
    }
```

- 向上填充

```cpp
Vars
    Plot plt;
Events
    OnInit()
    {
        plt.setOption("fillRgn","color",Blue); //设置区域填充颜色
    }
    OnBar(ArrayRef<Integer> indexs)
    {
        Numeric Ma5 = AverageFC(Close,5);
        Numeric Ma10 = AverageFC(Close,10); 
        plt.line("MA5",Ma5);
        plt.fillRgn("fillRgn",Ma5 > Ma10,Ma5,InvalidNumeric);
    }
```

- 向下填充
```cpp
Vars
    Plot plt;
Events
    OnInit()
    {
        plt.setOption("fillRgn","color",Blue); //设置区域填充颜色
    }
    OnBar(ArrayRef<Integer> indexs)
    {
        Numeric Ma5 = AverageFC(Close,5);
        Numeric Ma10 = AverageFC(Close,10); 
        plt.line("MA5",Ma5);
        plt.fillRgn("fillRgn",Ma5 > Ma10,InvalidNumeric,Ma5);
    }
```fillRgn",Ma5 > Ma10,Ma5,Ma10);
    }
```
