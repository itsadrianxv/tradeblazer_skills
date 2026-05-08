---
title: "HighestBar-最高值出现的Bar"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=522"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "522"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# HighestBar-最高值出现的Bar

### HighestBar-最高值出现的Bar

```cpp
Numeric HighestBar(Series<Numeric> Price,Numeric Length)
```

**说明：**

> 计算指定周期内的数值型序列值出现最高值的回溯周期索引。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price  | Series&lt;Numeric&gt; | 用于求最高值的值 |
| Length | Numeric | 需要计算的周期数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 最高值出现的Bar回溯周期索引 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Range[0:DataCount - 1]
        {
            if(CurrentBar <= 10)
            {    
                Numeric index = HighestBar(Open, 5);
                Print("Symbol:" + Symbol + ",HighestBar index:" + Text(index));
            }
        }
    }
```
