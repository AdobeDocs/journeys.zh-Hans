---
product: adobe campaign
title: lastIndexOf
description: 了解函数lastIndexOf
badge: label="旧版" type="Informative"
exl-id: e82f3c45-e2f0-421a-be7e-c52e4badebbf
product_v2:
  - id: cf67d108-ecf9-4fde-af49-3a3c39083bc8
    internal-label: Journey Orchestration
source-git-commit: fb1fab0403c7e717d85ead842f3e4df7e34782c4
workflow-type: tm+mt
source-wordcount: '64'
ht-degree: 18%
---
# lastIndexOf {#lastIndexOf}

返回第二个参数在第一个参数中最后一次出现的位置。 如果没有匹配项，则返回–1。

## 类别

字符串

## 函数语法

`lastIndexOf(<parameters>)`

## 参数

| 参数 | 类型 |
|-----------|------------------|
| 字符串 | 字符串 |
| 指定值 | 字符串 |

## 签名和返回的类型

`lastIndexOf(<string>,<string>)`

返回整数。

## 示例

`lastIndexOf("Hello, "l")`

返回3。

说明：

在“Hello”中，“l”的最后一次出现在位置3。
