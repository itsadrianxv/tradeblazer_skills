---
title: "TextMap-将参数中的映射表转化为字符串"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=376"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "376"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# TextMap-将参数中的映射表转化为字符串

### TextMap-将参数中的映射表转化为字符串

```cpp
String TextMap(MapRef value)
```

**说明：**

> 将参数中的映射表转化为字符串。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| value      | MapRef | 需要转化的映射表 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 转化后的字符串 |

**示例：**

```cpp
Events
    OnReady()
    {
        Map<Integer, String> arr;
        arr[1] = "aaa";
        arr[2] = "bbb";
        arr[3] = "ccc";
        Print("arr:" + TextMap(arr));
    } 
```

**输出：**

> arr:{{1:aaa},{2:bbb},{3:ccc}}
