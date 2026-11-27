---
product: adobe campaign
title: 关于操作活动
description: 了解操作活动
badge: label="旧版" type="Informative"
feature: Journeys
role: User
level: Intermediate
exl-id: 5436602f-af7a-41db-8b10-d3d28a6d0cd0
source-git-commit: 214d784f146c88c6a0ac4985ddfbf725a416a046
workflow-type: tm+mt
source-wordcount: '232'
ht-degree: 44%
---
# 关于操作活动 {#concept_hbj_hrt_52b}


>[!CAUTION]
>
>**希望了解 Adobe Journey Optimizer**？ 请单击[此处](https://experienceleague.adobe.com/zh-hans/docs/journey-optimizer/using/ajo-home){target="_blank"}获取 Journey Optimizer 文档。
>
>
>_本文档参考已被 Journey Optimizer 取代的旧版 Journey Orchestration 资料。 如果您对访问 Journey Orchestration 或 Journey Optimizer 有任何疑问，请联系帐户团队。_



从屏幕左侧的面板&#x200B;**[!UICONTROL Events]**&#x200B;和&#x200B;**[!UICONTROL Orchestration]**&#x200B;下方可以找到&#x200B;**[!UICONTROL Actions]**&#x200B;类别。

![](../assets/journey58.png)

这些活动代表不同的可用通信渠道。 您可以将它们组合在一起，创建跨渠道方案。

如果您有Adobe Campaign Standard，则以下现成的操作活动可用： **[!UICONTROL Email]**、**[!UICONTROL Push]**&#x200B;和&#x200B;**[!UICONTROL SMS]**。 请参见[此页面](../building-journeys/using-adobe-campaign-actions.md)。

如果您已配置自定义操作，则它们也会显示在此处（请参阅[此页面](../building-journeys/using-custom-actions.md)）。

将操作活动拖放到画布中时，您可以定义&#x200B;**[!UICONTROL Label]**。 这样，您就可以为操作名称添加后缀，该后缀将显示在画布的活动下方。 如果您在历程中多次使用相同的操作，并且希望更轻松地识别它们，则此功能非常有用。 此外，报告将更易于阅读。 您还可以添加可选的&#x200B;**[!UICONTROL Description]**。

![](../assets/journey59bis.png)

当操作或条件中发生错误时，个人历程将停止。 使其继续的唯一方法是选中 **[!UICONTROL Add an alternative path in case of a timeout or an error]** 框。 请参阅[此小节](../building-journeys/using-the-journey-designer.md#paths)。
