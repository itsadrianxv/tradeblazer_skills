---
title: "IsStartBar-是否为启动时间点"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=798"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "798"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# IsStartBar-是否为启动时间点

### IsStartBar-是否为创建单元时间点  

```cpp
Bool IsStartBar()
```

**说明：**

> 是否为创建单元时间点。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 当前bar是创建单元时间点，返回True，否则返回Flase |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Range[0:DataCount-1]
        {
            Bool ret = IsStartBar();
            if(ret)
            {
                Print("IsStartBar:" + IIFString(ret, "True", "False"));
                Print(Symbol + ",CurrentBar:" + Text(CurrentBar));
            }
        }
    }
```
