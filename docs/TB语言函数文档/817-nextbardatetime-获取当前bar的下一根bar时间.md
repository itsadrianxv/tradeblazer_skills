---
title: "NextBarDateTime-获取当前bar的下一根bar时间"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=817"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "817"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# NextBarDateTime-获取当前bar的下一根bar时间

### NextBarDateTime-获取当前bar的下一根bar时间 

```cpp
TimeStamp NextBarDateTime()
```

**说明：**

> 获取当前bar的下一根bar时间，支持bar回溯。<br>
> v1.3.3.0版本修改。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| TimeStamp | 下一根bar<a href="/helper?product_id=999&search=时间&type=search" target=_blank>时间</a> |

**示例：**

```cpp
Events
     OnBar(ArrayRef<Integer> indexs)
    {
        Print("NextBarDateTime,date:" + Text(NextBarDateTime));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar时间 ]&type=search" target=_blank>[ 案例：bar时间 ]</a>
