---
title: "Fact-阶乘"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=503"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "503"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Fact-阶乘

### Fact-阶乘

```cpp
Integer Fact(Numeric x)
```

**说明：**

> 返回数的阶乘。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| x      | Numeric | 要计算其阶乘的非负数，如果输入的x不是整数，则截尾取整 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 数的阶乘 |

**示例：**

```cpp
Events
    OnInit()
    {
        //返回数的阶乘
        Print("Fact:" + Text(Fact(5)));
        Print("Fact:" + Text(Fact(0)));//0的阶乘为1
        Print("Fact:" + Text(Fact(-5)));//负数的阶乘无效
    }
```

**输出：**

> Fact:120<br>
> Fact:1<br>
> Fact:N/A
