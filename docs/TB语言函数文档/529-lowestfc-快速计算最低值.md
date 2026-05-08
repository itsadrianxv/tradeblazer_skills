---
title: "LowestFC-快速计算最低值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=529"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "529"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# LowestFC-快速计算最低值

### LowestFC-快速计算最低值

```cpp
Numeric LowestFC(Numeric Price,Numeric Length)
```

**说明：**

> 计算指定周期内的数值型序列值的最低值。<br>
> 特别注意：在同一个策略代码的函数调用中，length参数不能改变，否则会引起计算错误。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price  | Numeric | 用于求最低值的值 |
| Length | Numeric | 需要计算的周期数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定周期内的数值型序列值的最低值 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Range[0:DataCount - 1]
        {
            if(CurrentBar <= 10)
            {    
                Numeric value = LowestFC(Open, 5);
                Print("Symbol:" + Symbol + ",LowestFC value:" + Text(value));
            }
        }
    }
```
