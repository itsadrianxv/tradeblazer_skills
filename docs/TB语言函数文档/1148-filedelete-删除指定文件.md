---
title: "FileDelete-删除指定文件"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=1148"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "1148"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# FileDelete-删除指定文件

### FileDelete-删除指定文件 

```cpp
Bool FileDelete(String strPath,bool async = true)
```

**说明：**

> 删除指定文件。但是TBL格式的只是清空文件。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| strPath  | String |指定文件的路径，请使用全路径表示，并使用\\做路径分割符，否则会执行失败|
| async    | Bool   |是否异步操作文件，默认异步|

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Bool |执行成功返回True，执行失败返回False|

**示例：**

```cpp
Events
    OnInit()
    {
        String filePath = "D:\\abc.csv";
        Array<Array<String>> rvalue;
        Bool ret = ReadCSVFile(filePath, rvalue);
        Print("ReadCSVFile:" + IIFString(ret, "True", "False") + "," + TextArray(rvalue));
        ret = FileDelete(filePath);
        Print("FileDelete:" + IIFString(ret, "True", "False"));
        ArrayClear(rvalue);
        ret = ReadCSVFile(filePath, rvalue);
        Print("ReadCSVFile:" + IIFString(ret, "True", "False") + "," + TextArray(rvalue));
    }
```
