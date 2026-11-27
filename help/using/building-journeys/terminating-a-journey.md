---
product: adobe campaign
title: 终止历程
description: 了解如何终止历程
badge: label="旧版" type="Informative"
feature: Journeys
role: User
level: Intermediate
exl-id: 2d1b9d6b-0a53-436c-b251-ce77cb931aaa
source-git-commit: 214d784f146c88c6a0ac4985ddfbf725a416a046
workflow-type: tm+mt
source-wordcount: '412'
ht-degree: 18%
---
# 终止历程


>[!CAUTION]
>
>**希望了解 Adobe Journey Optimizer**？ 请单击[此处](https://experienceleague.adobe.com/zh-hans/docs/journey-optimizer/using/ajo-home){target="_blank"}获取 Journey Optimizer 文档。
>
>
>_本文档参考已被 Journey Optimizer 取代的旧版 Journey Orchestration 资料。 如果您对访问 Journey Orchestration 或 Journey Optimizer 有任何疑问，请联系帐户团队。_


**[!UICONTROL Stop]**&#x200B;和&#x200B;**[!UICONTROL Close to new entrances]**&#x200B;选项允许您终止&#x200B;**实时**&#x200B;历程。 关闭历程涉及&#x200B;**新客户在历程中的到达被阻止**，并且已进入历程的客户能够体验到历程的结尾。 这是终止历程的最推荐方法，因为它为客户提供最佳体验。 停止历程涉及已进入历程的人员都在进程中停止。 旅程基本上是关闭的。

>[!NOTE]
>
>请注意，您无法继续已关闭或已停止的历程。
>
>此[部分](../building-journeys/journey.md#ending_a_journey)介绍了历程结束的概念。

## 关闭历程

您可以手动关闭历程，以确保已进入历程的客户可以完成其路径，但新用户无法进入历程。

关闭时，历程的状态将为&#x200B;**[!UICONTROL Closed (no entrance)]**。 在默认全局超时30天后，历程将切换到&#x200B;**已完成**&#x200B;状态。 请参阅此[部分](../building-journeys/changing-properties.md#entrance)。

无法重新启动或删除已关闭的历程版本。 您可以创建新版本或复制该版本。 只能删除已完成的历程。

当鼠标悬停在历程列表中的历程上时，单击&#x200B;**[!UICONTROL Close to new entrances]**&#x200B;可关闭历程。

![](../assets/do-not-localize/journey-finish-quick-action.png)

您还可以：

1. 在&#x200B;**[!UICONTROL Home]**&#x200B;中，单击要关闭的历程。
1. 单击右上方的向下箭头。

   ![](../assets/finish_drop_down_list.png)

1. 单击 **[!UICONTROL Close to new entrances]**。 出现一个对话框。
1. 单击 **[!UICONTROL Close to new entrances]** 确认。

## 停止旅程

当发生紧急情况并且所有处理需要立即在历程中结束时，您可以停止历程。

无法重新启动停止的历程版本。

停止后，历程的状态将为&#x200B;**[!UICONTROL Stopped]**。

您可以停止历程（例如，如果营销人员发现历程定位了错误的受众，或者应该投放消息的自定义操作无法正常工作……），方法是在历程列表中的历程上鼠标悬停时单击&#x200B;**[!UICONTROL Stop]**。

![](../assets/do-not-localize/journey-stop-quick-action.png)

您还可以：

1. 在&#x200B;**[!UICONTROL Home]**&#x200B;中，单击要停止的历程。
1. 单击右上方的向下箭头。

![](../assets/finish_drop_down_list.png)

1. 单击 **[!UICONTROL Stop]**。 出现一个对话框。
1. 单击 **[!UICONTROL Stop]** 确认。
