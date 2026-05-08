---
title: "GetProperty-获取所有合约属性"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1004"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1004"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetProperty-获取所有合约属性

### GetProperty-获取所有合约属性 

```cpp
Bool GetProperty(ArrayRef<CodeProperty> props)
```

**说明：**

> 获取所有合约属性。 

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| props  | ArrayRef&lt;CodeProperty&gt; | 所有合约属性列表 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 表示获取成功或失败 |

**示例：**

```cpp
Events
    OnInit()
    {
         Array<CodeProperty> props;
         //获取所有合约属性
         Bool ret = GetProperty(props);
         Print("GetProperty:" + IIFString(ret, "True", "False") + "," + TextArray(props));
    }
```
