---
title: "ReadCSVFile-读取指定的csv文件"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1146"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1146"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# ReadCSVFile-读取指定的csv文件

### ReadCSVFile-读取指定的csv文件 

```cpp
Bool ReadCSVFile(String path, ArrayRef<Array<String>> rValue)
```

**说明：**

> 读取指定的csv文件。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| path  | String                 |文件路径|
| rValue| ArrayRef<Array&lt;string&gt;>|csv文件内容|

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool | 返回True表示成功，False表示失败 |

**示例：**

```cpp
Events
    OnInit()
    {
        Array<Array<String>> rvalue;
        Bool ret = ReadCSVFile("D:\\abc.csv", rvalue);
        Print("ReadCSVFile:" + IIFString(ret, "True", "False") + "," + TextArray(rvalue));
    }
```
