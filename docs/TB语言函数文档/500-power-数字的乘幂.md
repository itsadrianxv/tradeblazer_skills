---
title: "Power-数字的乘幂"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=500"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "500"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Power-数字的乘幂

### Power-数字的乘幂

```cpp
Numeric Power(Numeric x,Numeric y)
```

**说明：**

> 给定数字的乘幂。 可以用"^"运算符代替函数 Power来表示对底数乘方的幂次，例如 5^2。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| x      | Numeric | 底数，可以为任意实数 |
| y      | Numeric | 指数，x按该指数次幂乘方 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 给定数字的乘幂 |

**示例：**

```cpp
Events
    OnInit()
    {
        //返回给定数字的乘幂
        Print("Power:" + Text(Power(2, 2)));
        Print("Power:" + Text(Power(2, 1)));
        Print("Power:" + Text(Power(2, 0.5)));
        Print("Power:" + Text(Power(2, 0)));
        Print("Power:" + Text(Power(2, -2)));
        Print("Power:" + Text(Power(-2, 2)));
        Print("Power:" + Text(Power(-2, 1)));
        Print("Power:" + Text(Power(-2, 0)));
        Print("Power:" + Text(Power(-2, -2)));
        Print("Power:" + Text(Power(-2, 0.5)));//负数的偶次方根无实数解
    }
```

**输出：**

> Power:4<br>
> Power:2<br>
> Power:1.414214<br>
> Power:1<br>
> Power:0.25<br>
> Power:4<br>
> Power:-2<br>
> Power:1<br>
> Power:0.25<br>
> Power:N/A
