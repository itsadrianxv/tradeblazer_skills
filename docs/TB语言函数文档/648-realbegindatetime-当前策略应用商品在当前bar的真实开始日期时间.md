---
title: "RealBeginDateTime-当前策略应用商品在当前Bar的真实开始日期时间"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=648"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "648"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# RealBeginDateTime-当前策略应用商品在当前Bar的真实开始日期时间

**说明：**

当前策略应用商品在当前Bar的真实开始日期时间。<br>

**参数：**

**返回值：**

|类型|说明|
|-|-|
|TimeStamp|当前Bar的真实开始日期时间|

**示例：**
```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
       Print(Text(RealBeginDateTime()));
    }
```
