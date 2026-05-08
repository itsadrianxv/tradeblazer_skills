---
title: "Hour-获得当前Bar的小时信息"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=807"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "807"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Hour-获得当前Bar的小时信息

### Hour-获得当前Bar的小时信息 

```cpp
Integer Hour()
```

**说明：**

> 获得当前Bar的小时信息，格式为0-23之间的整数，支持bar回溯。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 当前Bar的小时信息，格式为0-23之间的整数 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("Hour:" + Text(Hour()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar时间 ]&type=search" target=_blank>[ 案例：bar时间 ]</a>
