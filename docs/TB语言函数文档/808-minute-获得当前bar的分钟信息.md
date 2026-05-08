---
title: "Minute-获得当前Bar的分钟信息 "
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=808"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "808"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Minute-获得当前Bar的分钟信息 

### Minute-获得当前Bar的分钟信息 

```cpp
Integer Minute()
```

**说明：**

> 获得当前Bar的分钟信息，格式为0-59之间的整数，支持bar回溯。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 当前Bar的分钟信息，格式为0-59之间的整数 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("Minute:" + Text(Minute()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar时间 ]&type=search" target=_blank>[ 案例：bar时间 ]</a>
