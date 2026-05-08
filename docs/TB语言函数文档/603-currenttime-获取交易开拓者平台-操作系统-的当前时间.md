---
title: "CurrentTime-获取交易开拓者平台(操作系统)的当前时间"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=603"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "603"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# CurrentTime-获取交易开拓者平台(操作系统)的当前时间

```cpp
TimeStamp CurrentTime(Integer type = 0)
```

**说明：**

> 获取交易开拓者平台(操作系统)的当前时间。格式为0.HHMMSS的浮点数。<br>
> 如果当前时间为11:34:21，CurrentTime返回值为0.113421。<br>
> v1.3.3.0版本修改。

**参数：**
| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| type | Integer | 时间类型:0:回放模式下表示回放时间，非回放模式下表示当前时间;1:当前时间,不受模式影响|

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| TimeStamp | 交易开拓者平台的当前[时间](#48.14 TimeStamp-毫秒时间) |

**示例：**

```cpp
Events
    OnInit()
    {
        Print("CurrentTime:" + Text(CurrentTime()));
    }
```
