---
title: "CountIf-获取最近N周期条件满足的计数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=964"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "964"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# CountIf-获取最近N周期条件满足的计数

### CountIf-获取最近N周期条件满足的计数

```cpp
Numeric CountIf(Bool TestCondition, Numeric Length)
```

**说明：**

> 获取最近N周期条件满足的计数。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| TestCondition | Bool    | 传入的条件表达式 |
| Length        | Numeric | 计算条件的周期数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 最近N周期条件满足的计数 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("PercentR:" + Text(CountIf(Close > Open , 10)));
    }
```
