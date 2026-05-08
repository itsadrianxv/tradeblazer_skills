---
title: "StringToTime-将字符串转化为时间"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=621"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "621"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# StringToTime-将字符串转化为时间

### StringToTime-将字符串转化为时间

```cpp
TimeStamp StringToTime(String strTime)
```

**说明：**

> 将字符串转化为时间。系统只识别以下格式HH:MM:SS，无效的输入返回0。<br>
> v1.3.3.0版本修改。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| strTime | String | 时间字符串 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| TimeStamp | <a href="/helper?product_id=999&search=时间&type=search" target=_blank>时间</a> |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("StringToTime:" + Text(StringToTime("16:56:52")));
        Print("StringToTime:" + Text(StringToTime("165652")));
    }
```

**输出：**

> StringToTime:0.165652<br>
> StringToTime:0
