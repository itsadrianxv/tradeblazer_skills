---
title: "OnBar-Bar数据更新驱动"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1068"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1068"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# OnBar-Bar数据更新驱动

### OnBar-Bar数据更新驱动 

```cpp
void OnBar(ArrayRef<Integer> indexs)
```

**说明：**

> 当Bar更新变化时驱动。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| indexs | ArrayRef&lt;Integer&gt; | 表示更新的图层编号数组 |

**返回值：** 无

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Buy(1,0,Enum_Signal_NotSend);
    }
```
