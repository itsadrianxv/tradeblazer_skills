---
title: "Round-指定位数四舍五入"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=489"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "489"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Round-指定位数四舍五入

### Round-指定位数四舍五入

```cpp
Numeric Round(Numeric x,Integer y)
```

**说明：**

> 返回某个数字按指定位数四舍五入后的数字。<br>
> 如果y大于0，则舍入到指定的小数位。<br>
> 如果y等于0，则舍入到最接近的整数。<br>
> 如果y小于0，则在小数点左侧进行舍入。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| x      | Numeric | 需要四舍五入的任意实数 |
| y      | Integer | 舍入后的数字的位数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 舍入后的数字 |

**示例：**

```cpp
Events
    OnInit()
    {
        //返回某个数字按指定位数舍入后的数字
        Print("Round:" + Text(Round(123.456, 1)));
        Print("Round:" + Text(Round(123.456, 0)));
        Print("Round:" + Text(Round(123.456, -1)));
        Print("Round:" + Text(Round(-123.456, 1)));
        Print("Round:" + Text(Round(-123.456, 0)));
        Print("Round:" + Text(Round(-123.456, -1)));
    }
```

**输出：**

> Round:123.5<br>
> Round:123<br>
> Round:120<br>
> Round:-123.5<br>
> Round:-123<br>
> Round:-120
