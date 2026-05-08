---
title: "PushStatusMsg-发送状态消息到界面"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1163"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1163"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# PushStatusMsg-发送状态消息到界面

### PushStatusMsg-发送状态消息到界面 

```cpp
void PushStatusMsg(String msg)
```

**说明：**

> 发送状态消息到界面。  

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| msg    | String | 状态消息 |

**返回值：**无

**示例：**

```cpp
Events
    OnInit()
    {
        PushStatusMsg("OnInit end");
    }
```
