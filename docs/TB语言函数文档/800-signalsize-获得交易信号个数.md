---
title: "SignalSize-获得交易信号个数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=800"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "800"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SignalSize-获得交易信号个数

### SignalSize-获得交易信号个数 

```cpp
Integer SignalSize()
```

**说明：**

> 获得交易信号个数。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 交易信号个数 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Range[0:DataCount-1]
        {
            Buy(1);
            Print(Symbol + ",SignalSize:" + Text(SignalSize()));
        }
    }
```
