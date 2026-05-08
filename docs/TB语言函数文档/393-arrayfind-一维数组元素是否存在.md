---
title: "ArrayFind-一维数组元素是否存在"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=393"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "393"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ArrayFind-一维数组元素是否存在

### ArrayFind-一维数组元素是否存在

```cpp
Bool ArrayFind(Array<Bool> arr, Bool val)
Bool ArrayFind(Array<Integer> arr, Integer val)
Bool ArrayFind(Array<Numeric> arr, Numeric val)
Bool ArrayFind(Array<String> arr, String val)
```

**说明：**

> 查找元素在指定的数组中是否存在

**参数：**

| 参数名 | 类型                           | 说明       |
| ------ | ------------------------------ | ---------- |
| arr    | Array                          | 待查找数组 |
| val    | Bool、Integer、Numeric、String | 待查找元素 |

**返回值：**   

| 类型 | 说明                                                         |
| ---- | ------------------------------------------------------------ |
| Bool | True表示数组中包含有指定元素 False表示数组中没有查询到指定元素 |

**示例：**

```cpp
Vars
    Array<Numeric> baseArray;
Events
    OnInit()
    {
        baseArray = [1,2,3,4,5];
        Bool isContain = ArrayFind(baseArray,3);
        //数组中包含查找元素
        Print(IIFString(isContain,"数组中包含查找元素","数组中不包含查找元素"));
    }
```

**输出：**

> 数组中包含查找元素
