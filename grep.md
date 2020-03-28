<font size=5>


[TOC]

# 一、grep是什么


grep是过滤工具

# 二、grep常见参数

```shell
grep [OPTIONS] PATTERN [FILE...]
grep [OPTIONS] [-e PATTERN]...  [-f FILE]...  [FILE...]

OPTIONS:
    -e: 使用正则搜索
    -i: 不区分大小写
    -v: 反向过滤
    -w: 按单词搜索
    -c: 统计匹配到的次数
    -n: 显示行号
    -r: 逐层遍历目录查找
    --color: 匹配到的内容高亮显示
    --include: 指定匹配的文件类型
    --exclude: 过滤不需要匹配的文件类型
```



# 三、grep举例

## 1.多文件查询

```shell
grep leo logs.log logs_back.log
```

## 2.查找即包含leo又包含li的行

```shell
grep leo logs.log | grep li
```

## 3.查找匹配leo或者匹配li的行

```shell
grep 'leo \| li' logs.log
```

## 4.不区分大小写

```shell
grep -i leo logs.log
```

## 5.使用正则表达式

```shell
#匹配小写字母出现3-5个的单词
grep -e '[a-z]\{3,5\}' logs.log
```

## 6.查找不包含leo的行

```shell
grep -v leo logs.log
```

## 7.统计包含leo的行数

```shell
grep -c leo logs.log
```

## 8遍历当前目录及所有子目录查找匹配leo的行

```shell
grep -r leo .
可以使用grep -v Binary过滤掉二进制文件
grep -r leo . | grep -v Binary
```

## 9.在当前目录及所有子目录查找所有java文件中查找leo

```shell
grep -r leo . --include "*.java"
```

## 10.查找并输出到指定文件

```shell
grep leo logs.log > result.log
```

## 11.查找以leo开头的行

```shell
grep ^leo logs.log
```

## 12.查找以leo结尾的行

```shell
grep leo$ logs.log
```

## 13.查找空行

```shell
grep ^$ logs.log
```

