---
title: "Fisher-Fisher变换"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=572"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "572"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Fisher-Fisher变换

### Fisher-Fisher变换

```cpp
Numeric Fisher(Numeric Price)
```

**说明：**

> 计算数值型值的Fisher变换值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price  | Numeric | 用于求Fisher变换的值，其有效区间为(-1, 1),如果传入参数不在此区间，返回-999 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 数值型值的Fisher变换值 |

**示例：**

```cpp
Events
    OnInit()
    {
        //求Fisher变换
        Print("Fisher:" + Text(Fisher(0.456)));
        Print("Fisher:" + Text(Fisher(0)));
        Print("Fisher:" + Text(Fisher(-0.456)));
        Print("Fisher:" + Text(Fisher(0.999999)));
        Print("Fisher:" + Text(Fisher(-0.999999)));
    }
```

**输出：**

> Fisher:0.492249<br>
> Fisher:0<br>
> Fisher:-0.492249<br>
> Fisher:7.254329<br>
> Fisher:-7.254329
