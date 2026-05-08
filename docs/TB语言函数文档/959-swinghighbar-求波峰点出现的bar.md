---
title: "SwingHighBar-求波峰点出现的Bar"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=959"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "959"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SwingHighBar-求波峰点出现的Bar

### SwingHighBar-求波峰点出现的Bar 

```cpp
Numeric SwingHighBar(Numeric Instance,Numeric Price,Numeric Strength,Numeric Length)
```

**说明：**

> 该函数计算指定周期内的数值的波峰点出现的Bar到当前Bar的回溯周期索引值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Instance | Numeric | 设置返回哪一个波峰点，1 - 最近的波峰点，2 - 倒数第二个，以此类推 |
| Price    | Numeric | 用于求波峰点的值 |
| Strength | Numeric | 设置转折点两边的需要的周期数，必须小于Length |
| Length   | Numeric | 需要计算的周期数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定周期内的数值的波峰点出现的Bar到当前Bar的回溯周期索引值 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("SwingHighBar:" + Text(SwingHighBar(1,Close,2,8)));
    }
```
