---
title: 步骤事件字段列表
description: 步骤事件字段列表
badge: label="旧版" type="Informative"
feature: Journeys
topic: Content Management
role: User
level: Intermediate
exl-id: b7568080-b88c-415c-9d3f-cc1361664838
source-git-commit: 214d784f146c88c6a0ac4985ddfbf725a416a046
workflow-type: tm+mt
source-wordcount: '361'
ht-degree: 31%
---
# 步骤事件字段列表 {#sharing-field-list}


>[!CAUTION]
>
>**希望了解 Adobe Journey Optimizer**？ 请单击[此处](https://experienceleague.adobe.com/zh-hans/docs/journey-optimizer/using/ajo-home){target="_blank"}获取 Journey Optimizer 文档。
>
>
>_本文档参考已被 Journey Optimizer 取代的旧版 Journey Orchestration 资料。 如果您对访问 Journey Orchestration 或 Journey Optimizer 有任何疑问，请联系帐户团队。_


步骤事件字段按类别组织。

* 调试信息字段
* 历程字段
* 配置文件字段
* 服务事件字段

## debugInfo

| 字段名称 | 类型 | 描述 |
|---|---|------------|
| requestid | 字符串 | Journey Orchestration用于跟踪请求流的请求ID。 |

## 历程

此字段组在历程模式中使用（与journeyStepEvent相关）。 它包含以下字段：

| 字段名称 | 类型 | 说明 |
|---|---|------------|
| ID | 字符串 | 给定历程的标识符 |
| 版本ID | 字符串 | 历程版本的ID。 此id表示历程的身份 |
| name | 字符串 | 历程的名称 |
| 描述 | 字符串 | 历程描述 |
| version | 字符串 | 版本，表示为`major`.`minor` |

## 个人资料

此字段组特定于journeyStepEvent：此事件与历程相关，不具有identityMap，描述配置文件身份（如果有）。

对于journeyStepEvent，我们还需要添加与标识相关的字段：

| 字段名称 | 类型 | 说明 |
|---|---|------------|
| ID | 字符串 | 用户档案标识符标识历程中发送/使用的用户档案。 例如： foo@adobe.com。 |
| namespace | 字符串 | 此字段描述在历程中使用的配置文件引用的命名空间。 例如：电子邮件、ECID |

## serviceEvents

此mixin包含与用户档案导出作业对应的所有字段。

| 字段名称 | 类型 | 说明 |
|---|---|------------|
| ID | 字符串 | 触发的区段导出作业的标识符 |
| 状态 | 字符串 | 区段导出作业的状态：已排队、已启动、已完成 |
| exportCountTotal | 整数 | 区段导出作业的最大可能值 |
| exportCountRealized | 整数 | 通过作业导出的实际区段数 |
| exportCountFailed | 整数 | 通过作业导出时失败的区段数 |
| exportSegmentId | 字符串 | 正在导出的区段的标识符 |
| 事件类型 | 字符串 | 指示它是否为信息事件的错误事件的事件类型：信息，错误 |
| eventcode | 字符串 | 指示相应eventType原因的错误代码 |

## stepEvents

此类别包含原始步骤事件字段。 请参阅此[章节](../building-journeys/sharing-legacy-fields.md)。
