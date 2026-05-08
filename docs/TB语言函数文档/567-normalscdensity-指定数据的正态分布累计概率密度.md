---
title: "NormalSCDensity-指定数据的正态分布累计概率密度"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=567"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "567"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# NormalSCDensity-指定数据的正态分布累计概率密度

### NormalSCDensity-指定数据的正态分布累计概率密度

```cpp
Numeric NormalSCDensity(Numeric PriceValue)
```

**说明：**

> 求指定数据的正态分布累计概率密度。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| PriceValue | Numeric | 用于求正态分布累计概率密度的值 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定数据的正态分布累计概率密度 |

**示例：**

```cpp
Events
    OnInit()
    {
      //求指定数据的正态分布累计概率密度
        Numeric value = NormalSCDensity(2);
        Print("NormalSCDensity:" + Text(value)); 
    }
```

**输出：**

> NormalSCDensity:0.97725
