---
title: "CreateProperty-添加合约属性"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1002"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1002"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# CreateProperty-添加合约属性

### CreateProperty-添加合约属性 

```cpp
Bool CreateProperty(CodeProperty prop)
```

**说明：**

> 添加合约属性。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| prop   | CodeProperty | 需要添加的合约属性 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 表示添加成功或失败 |

**示例：**

```cpp
Events
    OnInit()
    {
         CodeProperty cp;
         //获取Bar上的合约属性
         Bool ret = GetProperty(cp);
         Print("GetProperty:" + IIFString(ret, "True", "False"));
         cp.symbol = "my" + cp.symbol;
         //添加自定义合约属性
         ret = CreateProperty(cp);
         Print("CreateProperty:" + IIFString(ret, "True", "False"));
    }
```
