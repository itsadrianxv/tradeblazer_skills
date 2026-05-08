---
title: "OnBarClose-在下一根bar开始前重新执行当前bar最后一次"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1070"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1070"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# OnBarClose-在下一根bar开始前重新执行当前bar最后一次

### OnBarClose-在下一根bar开始前重新执行当前bar最后一次 

```cpp
void OnBarClose(ArrayRef<Integer> indexs)
```

**说明：**

> 在下一根bar开始前重新执行当前bar最后一次。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| indexs | ArrayRef&lt;Integer&gt; | 新bar的图层数组 |

**返回值：** 无

**示例：**

```cpp
Events
    OnBarClose(ArrayRef<Integer> indexs)
    {
        Integer i;
        For i = 0 To GetArraySize(indexs) - 1
        {
            Print("OnBarClose:" + Data[indexs[i]].Symbol + "," + Text(Data[indexs[i]].Date()));
        }
    }
```
