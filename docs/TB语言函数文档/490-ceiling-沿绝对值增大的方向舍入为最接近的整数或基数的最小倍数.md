---
title: "Ceiling-沿绝对值增大的方向舍入为最接近的整数或基数的最小倍数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=490"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "490"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Ceiling-沿绝对值增大的方向舍入为最接近的整数或基数的最小倍数

### Ceiling-沿绝对值增大的方向舍入为最接近的整数或基数的最小倍数

```cpp
Numeric Ceiling(Numeric x,Numeric sig)
```

**说明：**

> 将参数x沿绝对值增大的方向，舍入为最接近的整数或基数sig的最小倍数。例如，如果您不愿意使用像"分"这样的零钱，而所要购买的商品价格为 $4.42，可以用公式 = Ceiling (4.42,0.1) 将价格舍入为以"角"表示。<br>
> 如果参数为非数值型，Ceiling返回无效值。<br>
> 无论数字符号如何，都按远离0点方向舍入。<br>
> 如果数字已经为sig的倍数，则不进行舍入。<br>
> 如果x和sig符号不同，Ceiling返回无效值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| x      | Numeric | 待舍入的数值 |
| sig    | Numeric | 基数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 舍入后的数值 |

**示例：**

```cpp
Events
    OnInit()
    {
        //将参数x沿绝对值增大的方向，舍入为基数sig的最小倍数
        Print("Ceiling:" + Text(Ceiling(12.34, 1.1)));
        Print("Ceiling:" + Text(Ceiling(12.34, 0.3)));
        Print("Ceiling:" + Text(Ceiling(-12.34, -1.2)));
        Print("Ceiling:" + Text(Ceiling(12.34, 0)));//基数为0无效        
        Print("Ceiling:" + Text(Ceiling(-12.34, 1.1)));//参数和基数符号不同无效
    }
```

**输出：**

> Ceiling:13.2<br>
> Ceiling:12.6<br>
> Ceiling:-13.2<br>
> Ceiling:N/A<br>
> Ceiling:N/A
