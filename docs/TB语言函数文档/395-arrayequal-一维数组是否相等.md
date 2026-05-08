---
title: "ArrayEqual-一维数组是否相等"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=395"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "395"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ArrayEqual-一维数组是否相等

### ArrayEqual-一维数组是否相等

```cpp
Bool ArrayEqual(ArrayRef lh, ArrayRef rh)
```

**功能：**

> 比较两个数组是否完全相等，所有元素对应相等

**说明：**

| 参数名 | 类型  | 说明               |
| ------ | ----- | ------------------ |
| lh     | Array | 待比较的第一个数组 |
| rh     | Array | 待比较的第二个数组 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | True表示两个数组完全相等，False表示两个数组不相等 |

**示例：**

```cpp
Vars
    Array<Numeric> cmpArray_1;
    Array<Numeric> cmpArray_2;
    Array<Numeric> cmpArray_3;
Events
    OnInit()
    {
        cmpArray_1 = [1,2,3,4,5];
        cmpArray_2 = cmpArray_1;
        cmpArray_3= [1,2,9];
        Bool isEqual = ArrayEqual(cmpArray_1,cmpArray_2);
        //两个数组比较相等
        Print(IIFString(isEqual,"两个数组比较相等","两个数组比较不相等"));
        isEqual = ArrayEqual(cmpArray_1,cmpArray_3);
        //两个数组比较不相等
        Print(IIFString(isEqual,"两个数组比较相等","两个数组比较不相等"));
    }
```

**输出：**

> 两个数组比较相等<br>
> 两个数组比较不相等
