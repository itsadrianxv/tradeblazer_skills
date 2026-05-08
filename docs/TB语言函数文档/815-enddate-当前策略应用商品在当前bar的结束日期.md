---
title: "EndDate-当前策略应用商品在当前Bar的结束日期"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=815"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "815"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# EndDate-当前策略应用商品在当前Bar的结束日期

### EndDate-当前策略应用商品在当前Bar的结束日期 

```cpp
TimeStamp EndDate()
```

**说明：**

> 当前策略应用商品在当前Bar的结束日期，支持bar回溯。<br>
> v1.3.3.0版本修改。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| TimeStamp | 当前Bar的结束<a href="/helper?product_id=999&search=日期&type=search" target=_blank>日期</a> |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("EndDate:" + Text(EndDate()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar时间 ]&type=search" target=_blank>[ 案例：bar时间 ]</a>
