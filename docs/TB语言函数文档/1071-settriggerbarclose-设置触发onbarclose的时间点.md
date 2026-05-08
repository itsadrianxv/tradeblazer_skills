---
title: "SetTriggerBarClose-设置触发OnBarClose的时间点"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1071"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1071"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SetTriggerBarClose-设置触发OnBarClose的时间点

### SetTriggerBarClose-设置触发OnBarClose的时间点 

```cpp
void SetTriggerBarClose(ArrayRef<Numeric> timePoint)
```

**说明：**

> 设置触发OnBarClose的时间点，时间点所在的Bar从设置的时间点开始触发OnBarClose。<br>
> 注：历史行情不生效，仅实时行情生效。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| timePoint | Array&lt;Numeric&gt; | 触发OnBarClose的时间点 |

**返回值：** 无

**示例：**

```cpp
Events
    OnReady()
    {
        Range[0:DataCount-1]
        {
            Array<Numeric> timePoint;
            Integer i;
            Print("GetSessionCount:" + Text(GetSessionCount));
            For i = 0 To GetSessionCount() - 1
            {
                Numeric ret = DateTimeAdd(GetSessionEndTime(i), -1);
                if(ret < 0)
                {
                    ret = DateTimeAdd(GetSessionEndTime(i), 86400 - 1);
                }
                ret = StringToTime(TimeToString(ret));
                Print("SetTriggerBarClose:" + Text(ret));
                ArrayPushBack(timePoint, ret);
            }
            SetTriggerBarClose(timePoint);
        }
    }
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("OnBar:" + DateTimeToString(MakeDateTime(Date, Time)));
    }
    
    OnBarClose(ArrayRef<Integer> indexs)
    {
        Print("OnBarClose:" + DateTimeToString(MakeDateTime(Date, Time)));
    }
```
