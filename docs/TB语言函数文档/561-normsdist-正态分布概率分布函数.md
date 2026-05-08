---
title: "Normsdist-正态分布概率分布函数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=561"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "561"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Normsdist-正态分布概率分布函数

### Normsdist-正态分布概率分布函数

```cpp
Numeric Normsdist(Numeric x = 0.1)
```

**说明：**

> 正态分布概率分布函数。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| x      | Numeric | 数值 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 正态分布概率分布函数值 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("Normsdist:" + Text(Normsdist(-0.3)));//正态分布概率分布函数
    }
```

**输出：**

> Normsdist:0.382031
