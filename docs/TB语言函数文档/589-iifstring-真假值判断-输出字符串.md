---
title: "IIFString-真假值判断，输出字符串"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=589"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "589"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# IIFString-真假值判断，输出字符串

### IIFString-真假值判断，输出字符串

```cpp
String IIFString(Bool Conditon,String TrueValue,String FalseValue)
```

**说明：**

> 执行真假值判断，根据逻辑测试的真假值返回不同的字符串。

**参数：**

| 参数名     | 类型   | 说明           |
| ---------- | ------ | -------------- |
| Condition  | Bool   | 判断条件       |
| TrueValue. | String | 条件为真字符串 |
| FalseValue | String | 条件为假字符串 |

**返回值：**

| 类型   | 说明                                                         |
| ------ | ------------------------------------------------------------ |
| String | Conditon条件为真返回TrueValue;Condtion条件为假返回FalseValue |

**示例：**

```cpp
Events
    OnInit()
    {
        String str = IIFString(True, "True", "False");//执行真假值判断
        Print("IIFString:" + str);
    }
```

**输出：**

> IIFString:True
