---
title: "Series-序列变量"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=365"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "365"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Series-序列变量

### Series-序列变量
**说明：**

> 序列变量按Bar存储数据，每个数据源都有一个序列变量，可以对序列变量进行回溯得到当前Bar之前的Bar上的变量数据。

**示例：**

```cpp
Vars
    Series<Integer> serValue(0);

Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Integer id;
        Range[id = 0 : DataCount - 1]
        {
            serValue = serValue[1] + 1 + id;
            if(CurrentBar == 10)
            {
                Integer i;
                For i = CurrentBar DownTo 0
                {
                    Print("barIndex:" + Text(CurrentBar - i) + ",serValue:" + Text(serValue[i]));
                }
            }
        }
    }
```
