---
title: "Floor-沿绝对值减小的方向去尾舍入为最接近的基数的倍数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=491"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "491"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Floor-沿绝对值减小的方向去尾舍入为最接近的基数的倍数

### Floor-沿绝对值减小的方向去尾舍入为最接近的基数的倍数

```cpp
Numeric Floor(Numeric x,Numeric sig)
```

**说明：**

> 将参数x沿绝对值减小的方向去尾舍入，使其等于最接近的sig的倍数。 如果任一参数为非数值参数，则Floor将返回错误值无效值。<br>
> 如果x和sig符号相反，则函数Floor将返回错误值无效值。<br>
> 不论x的正负号如何，舍入时参数的绝对值都将减小。如果x恰好是sig的倍数，则无需进行任何舍入处理。 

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
        //将参数x沿绝对值减小的方向去尾舍入，使其等于最接近的sig的倍数
        Print("Floor:" + Text(Floor(12.34, 1.1)));
        Print("Floor:" + Text(Floor(12.34, 0.3)));
        Print("Floor:" + Text(Floor(-12.34, -1.2)));
        Print("Floor:" + Text(Floor(12.34, 0)));//基数为0无效
        Print("Floor:" + Text(Floor(-12.34, 1.1)));//参数和基数符号不同无效
    }
```

**输出：**

> Floor:12.1<br>
> Floor:12.3<br>
> Floor:-12<br>
> Floor:N/A<br>
> Floor:N/A
