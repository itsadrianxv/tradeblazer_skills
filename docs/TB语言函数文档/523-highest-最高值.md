---
title: "Highest-最高值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=523"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "523"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Highest-最高值

### Highest-最高值

```cpp
Numeric Highest(Series<Numeric> Price,Numeric Length)
```

**说明：**

> 计算指定周期内的数值型序列值的最高值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price  | Series&lt;Numeric&gt; | 用于求最高值的值 |
| Length | Numeric | 需要计算的周期数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定周期内的数值型序列值的最高值 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Range[0:DataCount - 1]
        {
            if(CurrentBar <= 10)
            {    
                Numeric value = Highest(Open, 5);
                Print("Symbol:" + Symbol + ",Highest value:" + Text(value));
            }
        }
    }
```
