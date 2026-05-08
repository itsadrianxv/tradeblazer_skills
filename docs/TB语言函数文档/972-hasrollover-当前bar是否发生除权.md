---
title: "HasRollover-当前bar是否发生除权"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=972"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "972"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# HasRollover-当前bar是否发生除权

### HasRollover-当前bar是否发生除权 

```cpp
Bool HasRollover()
```

**说明：**

> 当前bar是否发生除权，支持bar回溯。

**参数：** 无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 发生除权返回True，否则返回False |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        //当前bar是否发生除权
        Print("HasRollover:" + IIFstring(HasRollover(), "True", "False"));
    }

```
