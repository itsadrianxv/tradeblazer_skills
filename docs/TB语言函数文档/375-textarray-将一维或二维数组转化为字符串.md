---
title: "TextArray-将一维或二维数组转化为字符串"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=375"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "375"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# TextArray-将一维或二维数组转化为字符串

### TextArray-将一维或二维数组转化为字符串

```cpp
String TextArray(ArrayRef arr)
String TextArray(ArrayRef<Array<...>> arr)
```

**说明：**

> 将一维或二维数组转化为字符串。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr      | ArrayRef、ArrayRef<Array<...>> | 需要转化的数组 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| String | 转化后的字符串 |

**示例：**

```cpp
Events
    OnReady()
    {
        Array<String> arr1 = ["aaa","bbb","ccc"];
        Print("arr1:" + TextArray(arr1));
        Array<String> arr2 = ["ddd","eee","fff"];
        Print("arr2:" + TextArray(arr2));
        Array<Array<String>> arr3;
        arr3[0] = arr1;
        arr3[1] = arr2;
        Print("arr3:" + TextArray(arr3));
    } 
```

**输出：**

> arr1:[aaa,bbb,ccc]<br>
> arr2:[ddd,eee,fff]<br>
> arr3:[[aaa,bbb,ccc],[ddd,eee,fff]]
