---
title: "OnExit-退出事件"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1067"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1067"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# OnExit-退出事件

### OnExit-退出事件 

```cpp
void OnExit()
```

**说明：**

> 退出事件 ，当策略单元停止运行的时候驱动。注意是，停止运行，不是停止自动交易。

**参数：** 无

**返回值：** 无

**示例：**

```cpp
Events
    //当前策略退出时触发
    OnExit()
    {
        Print("OnExit");
    }
```
