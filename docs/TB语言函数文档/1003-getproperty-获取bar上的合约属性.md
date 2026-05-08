---
title: "GetProperty-获取Bar上的合约属性"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1003"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1003"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetProperty-获取Bar上的合约属性

### GetProperty-获取Bar上的合约属性 

```cpp
Bool GetProperty(CodePropertyRef prop, Integer lBack = 0)
```

**说明：**

> 获取Bar上的合约属性。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| prop   | CodePropertyRef | 合约属性数据 |
| lBack  | Integer         | 当前Bar向前回溯的Bar数，默认值为当前Bar |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 表示获取成功或失败 |

**示例：**

```cpp
Events
    OnInit()
    {
         CodeProperty cp;
         //获取Bar上的合约属性
         Bool ret = GetProperty(cp, 0);
         Print("GetProperty:" + IIFString(ret, "True", "False") + "," + Text(cp));
    }
```
