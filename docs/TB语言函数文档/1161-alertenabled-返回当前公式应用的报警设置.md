---
title: "AlertEnabled-返回当前公式应用的报警设置"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1161"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1161"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# AlertEnabled-返回当前公式应用的报警设置

### AlertEnabled-返回当前策略应用的报警设置 

```cpp
Bool AlertEnabled()
```

**说明：**

> 返回当前策略应用的报警设置，既公式属性设置报警页面启动报警的复选框状态。

**参数：**无

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示当前策略启动报警，False表示当前策略没有启动报警 |

**示例：**

```cpp
Events
    OnInit()
    {
        Bool ret = AlertEnabled();
        Print("AlertEnabled:" + IIFString(ret, "True", "False"));
    }
```
