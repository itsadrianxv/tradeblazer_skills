---
title: "GetArraySize-二维数组行大小"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=408"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "408"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# GetArraySize-二维数组行大小

### GetArraySize-二维数组行大小

```cpp
Integer GetArraySize(ArrayRef<Array<...>> arr)
```

**说明：**

> 获取二维数组行大小。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| arr    | ArrayRef<Array<...>> | 需要获取大小的数组 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Integer | 数组的大小 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Array<Integer>> arr = [[1,2,3,4],[5,6,7,8],[9,10,11,12]];
        Print("GetArraySize:" + Text(GetArraySize(arr)));
    }
```

**输出：**

> GetArraySize:0,arr:[]<br>
> GetArraySize:6,arr:[[4,4,4],[4,4,4],[4,4,4],[4,4,4],[4,4,4],[4,4,5]]<br>
> GetArraySize:3
