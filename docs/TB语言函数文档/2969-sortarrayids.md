---
title: "SortArrayIds"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=2969"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "2969"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SortArrayIds

### SortArrayIds-一维数组排序返回双下标但不改变原数组

```cpp
void SortArrayIdsIds(ArrayRef<Numeric> mydata, ArrayRef<Integer>  id1, ArrayRef<Integer> id2,  Bool  sortflag)
```

**说明：**

> 获取数组排序的双重下标

**参数：**

| 参数名   | 类型    | 说明                                   |
| -------- | ------- | -------------------------------------- |
| mydata   | Array   | 待排序的数组                           |
| id1      | Array   | 数组下标为新排序号，数组值为数组原序号 |
| id2      | Array   | 数组下标为数组原序号，数组值新排序号   |
| sortflag | Bool    | True表示升序排序，False表示降序排序    |

**返回值：**无

**示例：**

```cpp
Vars
    Array<Numeric> arr;
    Array<Integer> id1;
    Array<Integer> id2;
Events
    OnInit()
    {
        arr = [8,6,9,7];
        //系统自动赋值id1 = [1,2,3,4];
        //系统自动赋值id2 = [1,2,3,4];
        SortArrayIds(arr, id1, id2,  False);//默认整个数组都参与排序
        Print("降序排序后结果,id1=" + TextArray(id1) + ",id2=" + TextArray(id2) + ",arr=" + TextArray(arr));
    }
```

**输出：**

> 降序排序后结果：id1=[3,1,4,2],id2=[2,4,1,3],arr=[8,6,9,7]
