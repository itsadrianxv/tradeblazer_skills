---
title: "Asinh-反双曲正弦值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=474"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "474"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Asinh-反双曲正弦值

### Asinh-反双曲正弦值

```cpp
Numeric Asinh(Numeric x)
```

**说明：**

> 返回参数的反双曲正弦值。<br>
> 反双曲正弦值的双曲正弦即等于此函数的参数值，因此Asinh (Sinh( x)) 的值等于 x。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| x      | Numeric | 任意实数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 反双曲正弦值 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("Asinh:" + Text(Asinh(2)));
    }
```

**输出：**

> Asinh:1.443635
