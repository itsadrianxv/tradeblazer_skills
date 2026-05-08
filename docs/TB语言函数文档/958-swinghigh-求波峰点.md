---
title: "SwingHigh-求波峰点"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=958"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "958"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SwingHigh-求波峰点

### SwingHigh-求波峰点 

```cpp
Numeric SwingHigh(Numeric Instance,Numeric Price,Numeric Strength,Numeric Length)
```

**说明：**

> 该函数计算指定周期内的数值的波峰点。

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
| Numeric | 指定周期内的数值的波峰点 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("SwingHigh:" + Text(SwingHigh(1,Close,2,10)));
    }
```
