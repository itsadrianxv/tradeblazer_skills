---
title: "ArrayCopy-一维数组内容复制"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=389"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "389"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ArrayCopy-一维数组内容复制

### ArrayCopy-一维数组内容复制

```cpp
void ArrayCopy(ArrayRef src, ArrayRef dst)
```

**说明：**

> 将src一维数组数组中所有的元素复制拷贝到dst一维数组中

**参数：**

| 参数名 | 类型  | 说明     |
| ------ | ----- | -------- |
| src    | Array | 原始数组 |
| dst    | Array | 目标数组 |

**返回值：** 无

**示例：**

```cpp
Vars
    Array<Numeric> src;
    Array<Numeric> dest;
Events
    OnInit()
    {
        //初始化数组内容
        src = [1,2,3,4,5];
        //将baseArray数组元素拷贝复制到dstArray
        ArrayCopy(src,dest);
        Integer size = GetArraySize(src);
        Print("size=" + Text(size) + ",src:" + TextArray(src));
        size = GetArraySize(dest);
        Print("size=" + Text(size) + ",dest:" + TextArray(dest));
    }
```

**输出：**

> size:5,baseArray:[1,2,3,4,5]<br>
> size:5,dstArray:[1,2,3,4,5]
