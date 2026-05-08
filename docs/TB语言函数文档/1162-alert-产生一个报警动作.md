---
title: "Alert-产生一个报警动作"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1162"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1162"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Alert-产生一个报警动作

### Alert-产生一个报警动作 

```cpp
Bool Alert(String strName)
```

**说明：**

> 产生一个报警动作，将strName信息返回给上层应用模块。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| strName | String | 报警提示信息 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 表示报警成功和失败 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
      Bool ret = Buy(0);
      if(!ret && AlertEnabled)
      {
          ret = Alert("Buy failure!");
          Print("Alert:" + IIFString(ret, "True", "False"));
      }
    }
```
