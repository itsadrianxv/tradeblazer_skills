---
title: "Ctan-余切值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=484"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "484"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Ctan-余切值

### Ctan-余切值

```cpp
Numeric Ctan(Numeric x)
```

**说明：**

> 返回给定角度的余切值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| x      | Numeric | 需要计算其余切值的实数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 余切值 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("Ctan:" + Text(Ctan(45 * Pi / 180)));
    }
```

**输出：**

> Ctan:1
