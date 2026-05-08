---
title: "PushBar-抛数据到公式系统"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=848"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "848"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# PushBar-抛数据到公式系统

### PushBar-抛数据到公式系统

```cpp
Bool PushBar(BarRef bar)
Bool PushBar(TickRef bar)
```

**说明：**

> 抛数据到公式系统。<br>
> 如果数据time小于当前currentbar时间，被忽略；<br>
> 如果数据time等于当前currentbar时间，立即生效，即刻可用；<br>
> 如果数据time大于当前currentbar时间，等待公式派发驱动。<br>
> 注意：在OnBar里面执行PushBar操作需要注意条件控制，否则容易死循环。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| bar    | BarRef、TickRef | 用于更新的bar数据 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 表示更新数据成功或失败 |

**示例：**

```cpp
Events
    OnBarOpen(ArrayRef<Integer> indexs)
    {
        if(CurrentBar == 10)
        {
            Bar val;
            Bool ret = GetBar(val, 0);
            Print("GetBar:" + IIFString(ret, "True", "False") + "," + Text(val));
            val.Open = val.Open * 1.1;
            val.High = val.High * 1.1;
            val.Low = val.Low * 1.1;
            val.Close = val.Close * 1.1;
            ret = PushBar(val);
            Print("PushBar:" + IIFString(ret, "True", "False"));
            ret = GetBar(val, 0);
            Print("GetBar:" + IIFString(ret, "True", "False") + "," + Text(val));
        }
    }
```
