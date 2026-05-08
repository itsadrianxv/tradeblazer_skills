---
title: "Local2UTC-本地时区时间转成UTC时间"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=623"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "623"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Local2UTC-本地时区时间转成UTC时间

### Local2UTC-本地时区时间转成UTC时间

```cpp
Integer Local2UTC(TimeStamp localDateTime)
```

**说明：**

> 本地时区时间转成UTC时间，返回UTC时间的毫秒数。<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| localDateTime | TimeStamp | 本地时区<a href="/helper?product_id=999&search=时间&type=search" target=_blank>时间</a> |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | UTC时间的毫秒数 |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("Local2UTC:" + Text(Local2UTC(20210125.165651973)));
    }
```

**输出：**

> Local2UTC:1611565011900
