---
title: "NormalDensity-指定数据的正态分布概率密度"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=565"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "565"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# NormalDensity-指定数据的正态分布概率密度

### NormalDensity-指定数据的正态分布概率密度

```cpp
Numeric NormalDensity(Numeric Price,Numeric Length)
```

**说明：**

> 计算指定周期内的数值型序列值的正态分布概率密度，数据无效时返回-1。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price  | Numeric | 用于求正态分布概率密度的值 |
| Length | Numeric | 需要计算的周期数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定周期内的数值型序列值的正态分布概率密度 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Range[0:DataCount - 1]
        {
            if(CurrentBar <= 10)
            {    
                //求指定数据的正态分布概率密度
                Numeric value = NormalDensity(High, 5);
                Print("Symbol:" + Symbol + ",NormalDensity:" + Text(value)); 
            }
        }
    }
```
