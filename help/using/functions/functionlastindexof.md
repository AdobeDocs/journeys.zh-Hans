---
product: adobe campaign
title: lastIndexOf
description: 了解函数lastIndexOf
badge: label="旧版" type="Informative"
feature: Journeys
role: Developer
level: Experienced
exl-id: e82f3c45-e2f0-421a-be7e-c52e4badebbf
product_v2:
  - id: cf67d108-ecf9-4fde-af49-3a3c39083bc8
    internal-label: Journey Orchestration
feature_v2:
  - id: 7de3230f-9523-5ba5-8d5c-2313288b27ef
    internal-label: Journeys
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 214d784f146c88c6a0ac4985ddfbf725a416a046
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
