---
title: "BeginDateTime-获取数据源设置的开始时间"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=973"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "973"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# BeginDateTime-获取数据源设置的开始时间

### BeginDateTime-获取数据源设置的开始时间 

```cpp
TimeStamp BeginDateTime()
```

**说明：**

> 获取数据源设置的开始时间。<br>
> v1.3.3.0版本修改。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| TimeStamp | 数据源设置的开始<a href="/helper?product_id=999&search=时间&type=search" target=_blank>时间</a> |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("BeginDateTime:" + Text(BeginDateTime()));
    }
```
