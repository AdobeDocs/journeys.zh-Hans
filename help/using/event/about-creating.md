---
product: adobe campaign
title: 创建事件
description: 了解如何创建事件
badge: label="旧版" type="Informative"
feature: Journeys
role: User
level: Intermediate
exl-id: 2ae8854a-c3e7-469d-9f89-25b54bc3e894
product_v2:
  - id: cf67d108-ecf9-4fde-af49-3a3c39083bc8
    internal-label: Journey Orchestration
feature_v2:
  - id: 7de3230f-9523-5ba5-8d5c-2313288b27ef
    internal-label: Journeys
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 214d784f146c88c6a0ac4985ddfbf725a416a046
workflow-type: tm+mt
source-wordcount: '603'
ht-degree: 60%
---
# 创建新事件 {#section_tbk_5qt_pgb}


>[!CAUTION]
>
>**希望了解 Adobe Journey Optimizer**？ 请单击[此处](https://experienceleague.adobe.com/zh-hans/docs/journey-optimizer/using/ajo-home){target="_blank"}获取 Journey Optimizer 文档。
>
>
>_本文档参考已被 Journey Optimizer 取代的旧版 Journey Orchestration 资料。 如果您对访问 Journey Orchestration 或 Journey Optimizer 有任何疑问，请联系帐户团队。_


以下是配置新事件的主要步骤：

1. 在顶部菜单中，单击&#x200B;**[!UICONTROL Events]**&#x200B;选项卡。 将显示事件列表。 有关该界面的详细信息，请参阅[此页面](../about/user-interface.md)。

   ![](../assets/journey5.png)

1. 单击&#x200B;**[!UICONTROL Add]**&#x200B;以创建新事件。 事件配置窗格将在屏幕右侧打开。 输入事件的名称。 您还可以添加描述。

   ![](../assets/journey6.png)

   >[!NOTE]
   >
   >请勿使用空格或特殊字符。 请勿使用超过 30 个字符。

1. 在&#x200B;**[!UICONTROL Event ID type]**&#x200B;字段中，选择要使用的事件类型。

   ![](../assets/journey6bis.png)

   * **基于规则**&#x200B;的事件：此类型的事件不生成 eventID。 在&#x200B;**事件ID条件**&#x200B;字段中，您只需定义一个规则，系统将使用该规则来识别将触发历程的相关事件。 此规则可以基于事件有效负荷中可用的任何字段，例如轮廓的位置或添加到轮廓购物车的项目数。

   * **系统生成的**&#x200B;事件：此类型需要eventID。 创建事件时会自动生成此eventID字段，并将其添加到有效负载预览。 推送事件的系统不应生成 ID，它应传递有效负荷预览中可用的 ID。 请参阅[此小节](../event/previewing-the-payload.md)。

   >[!NOTE]
   >
   >有关[此部分](../event/about-events.md)中事件类型的更多信息。
1. 使用此事件的旅程数显示在&#x200B;**[!UICONTROL Used in]**&#x200B;字段中。 您可以单击 **[!UICONTROL View journeys]**&#x200B;图标，以显示使用此事件的旅程列表。
1. 定义架构和有效负载字段：在这里，您可以选择 [!DNL Journey Orchestration] 预期接收的事件信息（通常称为有效负载）。 然后，您便能够在旅程中使用这些信息。 请参阅[此页](../event/defining-the-payload-fields.md)。
   >[!NOTE]
   >
   >选择&#x200B;**[!UICONTROL System Generated]**&#x200B;类型时，只有具有eventID类型mixin的架构可用。 当您选择&#x200B;**[!UICONTROL Rule Based]**&#x200B;类型时，所有体验事件架构都可用。

1. 对于基于规则的事件，请单击&#x200B;**[!UICONTROL Event ID condition]**&#x200B;字段中的。 使用简单表达式编辑器，定义系统将使用的条件，以识别将触发历程的事件。
   ![](../assets/alpha-event6.png)

   在我们的示例中，我们根据用户档案所在的城市编写了条件。 这意味着每当系统收到与此条件（**[!UICONTROL City]**&#x200B;字段和&#x200B;**[!UICONTROL Paris]**&#x200B;值）匹配的事件，它就会将其传递到Journey Orchestration。

   >[!NOTE]
   >
   >定义&#x200B;**[!UICONTROL Event ID condition]**&#x200B;时，高级表达式编辑器不可用。 在简单表达式编辑器中，并非所有运算符都可用，它们取决于数据类型。 例如，对于字符串类型的字段，可以使用“包含”或“等于”。

1. 添加命名空间。 此步骤是可选的，但还是建议您添加命名空间，以便您利用实时客户轮廓服务中存储的信息。 它定义事件具有的键类型。 请参阅[此页](../event/selecting-the-namespace.md)。
1. 定义键：从有效负载字段中选择一个字段或定义一个公式以标识与事件关联的个人。 如果您选择命名空间，此键将自动设置（但仍可编辑）。 事实上，[!DNL Journey Orchestration] 会选取应与命名空间对应的键（例如，如果您选择了电子邮件命名空间，则会自动选择电子邮件键）。 请参阅[此页](../event/defining-the-event-key.md)。
1. 单击 **[!UICONTROL Save]**。

   ![](../assets/journey7.png)

   事件现已配置完毕，可随时投入旅程。 还需要其他配置步骤以接收事件。 请参阅[此页](../event/additional-steps-to-send-events-to-journey-orchestration.md)。
