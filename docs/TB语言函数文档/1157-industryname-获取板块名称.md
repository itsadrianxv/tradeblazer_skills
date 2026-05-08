---
title: "IndustryName-获取板块名称"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1157"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1157"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# IndustryName-获取板块名称

### IndustryName-获取板块名称 

```cpp
String IndustryName(String id)
```

**说明：**

> 获取板块名称。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| id     | String | 板块代码 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 板块名称 |

**示例：**

```cpp
Events
    Oninit()
    {
      String name = IndustryName("F101007");
      Print("IndustryName:" + name);
    }
```
