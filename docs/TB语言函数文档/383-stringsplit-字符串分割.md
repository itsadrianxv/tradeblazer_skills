---
title: "StringSplit-字符串分割"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=383"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "383"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# StringSplit-字符串分割

### StringSplit-字符串分割

```cpp
Integer StringSplit(String str, String split, ArrayRef<String> retArray)
```

**说明：**

> 将给定str字符串根据设定的分隔符split分割字符串

**参数：**

| 参数名   | 类型   | 说明       |
| -------- | ------ | ---------- |
| str      | String | 原始字符串 |
| split    | String | 分割符     |
| retArray | Array  | 子串集合   |

**返回值：**

| 类型    | 说明                 |
| ------- | -------------------- |
| Integer | 返回当前子串集合大小 |

**示例：**

```cpp
Events
    OnInit()
    {
        String str = " asdfASDF 你好 ";
        Array<String> arr;
        Integer ret = StringSplit(str, " ", arr);//分割字符串
        Print("StringSplit:" + Text(ret) + ",values:" + TextArray(arr));
    }
```

**输出：**

> StringSplit:4,values:[,asdfASDF,你好,]
