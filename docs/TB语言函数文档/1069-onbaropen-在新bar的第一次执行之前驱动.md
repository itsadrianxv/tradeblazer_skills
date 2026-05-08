---
title: "OnBarOpen-在新bar的第一次执行之前驱动"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1069"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1069"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# OnBarOpen-在新bar的第一次执行之前驱动

### OnBarOpen-在新bar的第一次执行之前驱动

```cpp
void OnBarOpen(ArrayRef<Integer> indexs)
```

**说明：**

> 在新bar的第一次执行之前调用一次。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| indexs | ArrayRef&lt;Integer&gt; | 新bar的图层数组 |

**返回值：** 无

**示例：**

```cpp
Events
    OnBarOpen(ArrayRef<Integer> indexs)
    {
        Integer i;
        For i = 0 To GetArraySize(indexs) - 1
        {
            Print("OnBarOpen:" + Data[indexs[i]].Symbol + "," + Text(Data[indexs[i]].Date()));
        }
    }
```
