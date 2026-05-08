---
title: "FirstSignalIndex-获取当前策略应用商品第一个信号的Bar索引"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=932"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "932"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# FirstSignalIndex-获取当前策略应用商品第一个信号的Bar索引

### FirstSignalIndex-获取当前策略应用商品第一个信号的Bar索引  

```cpp
Integer FirstSignalIndex()
```

**说明：**

> 获取当前策略应用商品第一个信号的Bar索引。 

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 第一个信号的Bar索引，若没有信号，返回整型<a href="/helper?product_id=999&search=无效值&type=search" target=_blank>无效值</a>InvalidInteger |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Range[0:DataCount-1]
        {
            Print(Symbol + ",FirstSignalIndex:" + Text(FirstSignalIndex()));
        }
    }
```
