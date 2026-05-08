---
title: "GetArraySize-一维数组大小获取"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=385"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "385"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetArraySize-一维数组大小获取

### GetArraySize-一维数组大小获取

```cpp
Integer GetArraySize(ArrayRef arr)
```

**说明：**

> 获取给定数组的大小

**参数：**

| 参数名 | 类型  | 说明               |
| ------ | ----- | ------------------ |
| arr    | Array | 需要获取大小的数组 |

**返回值：**

| 类型    | 说明     |
| ------- | -------- |
| Integer | 数组大小 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Numeric> arr(2);//设置数组默认值
        Print("size:" + Text(GetArraySize(arr)) + ",arr:" + TextArray(arr));
        arr[5] = 5;
        Print("size:" + Text(GetArraySize(arr)) + ",arr:" + TextArray(arr));
        
        Array<Numeric> arr2 = [1,2,3,4,5,6,7,8,9,10];//初始化数组
        Print("size:" + Text(GetArraySize(arr2)) + ",arr:" + TextArray(arr2));
    }
```

**输出：**

> size:0,arr:[]<br>
> size:6,arr:[2,2,2,2,2,5]<br>
> size:10,arr:[1,2,3,4,5,6,7,8,9,10]
