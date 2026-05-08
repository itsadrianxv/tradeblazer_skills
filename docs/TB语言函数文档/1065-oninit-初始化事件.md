---
title: "OnInit-初始化事件"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1065"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1065"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# OnInit-初始化事件

### OnInit-初始化事件

```cpp
void OnInit()
```

**说明：**

> 策略执行前的初始化事件，只运行一次。<br>
> 只能依赖或使用Global等全局变量、全局设置信息。<br>
> 可以订阅数据，数据准备等操作。

**参数：** 无

**返回值：** 无
 
**示例：**

```cpp
Events
    OnInit()
    {
      Print("OnInit");
      SubscribeBar("rb888.SHFE", "1d", 20210101);
    }
```
