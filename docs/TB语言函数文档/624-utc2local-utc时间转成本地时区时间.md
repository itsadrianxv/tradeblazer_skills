---
title: "UTC2Local-UTC时间转成本地时区时间"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=624"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "624"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# UTC2Local-UTC时间转成本地时区时间

### UTC2Local-UTC时间转成本地时区时间

```cpp
TimeStamp UTC2Local(Integer msecSinceEpoch)
```

**说明：**

> UTC时间转成本地时区时间，返回本地时区时间。<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| msecSinceEpoch | Integer | UTC时间 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| TimeStamp | 本地时区<a href="/helper?product_id=999&search=时间&type=search" target=_blank>时间</a> |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("UTC2Local:" + Text(UTC2Local(1611565011900)));
    }
```

**输出：**

> UTC2Local:20210125.165652
