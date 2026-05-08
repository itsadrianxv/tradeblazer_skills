---
title: "MilliSecond-获得当前Bar的毫秒信息"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=810"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "810"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# MilliSecond-获得当前Bar的毫秒信息

### MilliSecond-获得当前Bar的毫秒信息 

```cpp
Integer MilliSecond()
```

**说明：**

> 获得当前Bar的毫秒信息，支持bar回溯。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 当前Bar的毫秒信息 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("MilliSecond:" + Text(MilliSecond()));
    }
```

<a href="/helper?product_id=999&search=[ 案例：bar时间 ]&type=search" target=_blank>[ 案例：bar时间 ]</a>
