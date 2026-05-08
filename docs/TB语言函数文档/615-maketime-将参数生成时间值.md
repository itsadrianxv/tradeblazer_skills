---
title: "MakeTime-将参数生成时间值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=615"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "615"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# MakeTime-将参数生成时间值

### MakeTime-将参数生成时间值

```cpp
Numeric MakeTime(Integer h,Integer m,Integer s)
```

**说明：**

> 将参数生成时间值，如果参数值无效，自动转化为最小的有效值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| h      | Integer | 小时信息，为0-23的整数 |
| m      | Integer | 分钟信息，为0-59的整数 |
| s      | Integer | 秒信息，为0-59的整数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 生成的时间值 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("MakeTime:" + Text(MakeTime(16, 56, 51)));
        Print("MakeTime:" + Text(MakeTime(343, 23, 25)));
    }
```

**输出：**

> MakeTime:0.165651<br>
> MakeTime:0.002325
