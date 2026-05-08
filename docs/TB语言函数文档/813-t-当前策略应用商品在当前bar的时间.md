---
title: "T-当前策略应用商品在当前Bar的时间"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=813"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "813"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# T-当前策略应用商品在当前Bar的时间

### T-当前策略应用商品在当前Bar的时间 

```cpp
TimeStamp T()
```

**说明：**

> 当前策略应用商品在当前Bar的时间，Time的简写，支持bar回溯。<br>
> v1.3.3.0版本修改。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| TimeStamp | 当前Bar的<a href="/helper?product_id=999&search=时间&type=search" target=_blank>时间</a> |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("T:" + Text(T()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar时间 ]&type=search" target=_blank>[ 案例：bar时间 ]</a>
