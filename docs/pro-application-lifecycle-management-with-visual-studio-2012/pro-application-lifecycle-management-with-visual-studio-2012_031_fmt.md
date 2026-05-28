# Scrum

当人们能够自我管理时，他们的工作效率最高；

人们对自己做出的承诺，比他人为他们做出的承诺（例如项目经理承诺某人应完成某项任务）更为重视；

人们在休息时间往往会有许多创意时刻；

人们总是会尽力做到最好；并且，

在被迫更加努力工作的压力下，开发人员会不由自主地、越来越严重地降低质量。

团队规模应为七人加减两人，以达到最佳效果。一个逻辑团队由一名程序员、一名测试人员、一名半职分析师/设计师和一名半职技术文档撰写员组成。最佳物理团队包含 2.5 个逻辑团队。团队根据优先级排序后的待办事项列表，决定每个冲刺中能够处理哪些事项。这种整体思维与传统项目管理相比是一个巨大的飞跃，需要一些时间来适应。有些人并不接受这种方式，并认为无法以这种方式工作。

## Scrum Master

`Scrum Master`负责 Scrum 流程，必须确保团队中的每个人、产品负责人或项目中涉及的任何其他人员都了解并理解该流程。`Scrum Master`要确保每个人都遵循 Scrum 流程的规则和实践。因此，`Scrum Master`并不管理团队，正如我们所见，团队是自我管理的。

如果团队内部发生冲突，`Scrum Master`应充当“润滑剂”，帮助团队顺利解决问题。保护团队免受外界干扰也是`Scrum Master`的职责，以便他们在冲刺期间能够安静地工作，专注于交付业务价值。以下根据 Ken Schwaber 的课程材料再次列出了`Scrum Master`的职责：

-   消除开发与客户之间的障碍，使客户能够直接驱动开发；

-   教导客户如何通过 Scrum 最大化投资回报率并实现其目标；

-   通过促进创造力和赋权来改善开发团队的生活；

-   以任何可能的方式提高开发团队的生产力；以及，

-   改进工程实践和工具，使每个功能增量都具备潜在的可交付性。

## Scrum 流程

既然我们已经了解了 Scrum 的基础知识，现在是时候看看 Scrum 项目期间会发生什么了。

### 产品待办事项列表与发布规划

产品负责人在为项目安排初始资金后，通过收集功能性需求和非功能性需求来整理产品待办事项列表。重点是将产品待办事项列表转化为功能，并对其进行优先级排序，以便能够带来最大业务价值或具有最高风险的需求优先处理。请记住，这种方法是一种价值优先范式，我们将业务价值放在首位。

![image](img/sq.jpg) **注意** 价值衡量的是每个时间点交付的价值，并将输入视为可变流量而非固定存量。如果您想了解更多信息，请参阅 Sam Guckenheimer 所著的《Software Engineering with Microsoft Visual Studio Team System》，Addison Wesley 出版社，2006 年。

然后，产品待办事项列表被划分为建议的发布版本（如有必要），这些版本应该能够立即实施。这意味着当一个发布版本完成时，我们应该能够立即将其投入生产，以便尽快开始获取业务价值。我们不必等到整个项目完成才能开始从利益相关者的投资中获得回报。

由于 Scrum 流程是一个适应性流程，这仅仅是起点。在项目进行过程中，产品待办事项列表及其优先级会随着业务需求的变化以及团队成功生成功能的情况而改变。持续的检查也会影响流程。

### Sprint 规划会议

当一个冲刺开始时，会以一次`sprint 规划会议`作为启动。在此会议上，产品负责人和团队根据产品负责人的优先级排序，决定在此冲刺期间要完成哪些工作。从产品待办事项列表中选择的项目将被放入冲刺待办事项列表中。

`sprint 规划会议`有时间限制，最长不能超过八小时。设置如此严格时间限制的原因是团队希望避免在应该做什么的问题上产生过多的文书工作。

会议分为两部分。前四个小时由团队和产品负责人一起度过，产品负责人介绍优先级最高的产品待办事项，团队就此向他/她提问，以便了解这些需求的含义。接下来的四个小时由团队使用，以便他们能够规划冲刺，并将选定的产品待办事项列表项分解到冲刺待办事项列表中。

### 每日 Scrum 会议

当项目启动后，每天以 15 分钟的每日 Scrum 会议或站立会议开始（参见图 3-11）。这是 24 小时检查。在此会议期间，每位团队成员回答三个问题：

![9781430243441_Fig03-11.jpg](img/9781430243441_Fig03-11.jpg)

图 3-11. Scrum 中的冲刺

-   自上次每日 Scrum 会议以来，你完成了什么？

-   你计划在下次每日 Scrum 会议之前在这个项目上做什么（你的承诺）？

-   在履行你对本次冲刺和这个项目的承诺时，遇到了哪些障碍？

召开此会议的目的是发现问题，从而能够及时对流程进行调整。`Scrum Master`有责任帮助团队成员消除他们可能遇到的任何障碍。

### Sprint 评审会议

当一个冲刺结束时，会举行一次`sprint 评审会议`。此会议也有时间限制，但为四小时而非八小时。产品负责人和利益相关者有机会看到团队在冲刺期间产出的成果，并对此进行反思。但重要的是要记住，此会议不是演示，而是相关人员之间的协作会议。

### Sprint 回顾会议

现在只剩下一个会议：`sprint 回顾会议`。`sprint 回顾会议`在`sprint 评审会议`和下一次`sprint 规划会议`之间举行。时间限制为三小时。`Scrum Master`鼓励团队调整开发流程（仍然在 Scrum 流程和实践框架的边界内），以便流程在下一个冲刺中更有效。

### Scrum of Scrums

如果我们有一个比仅由大约七人组成的团队更大的项目，会发生什么？Scrum 能否扩展以处理这种情况？根据 Mike Cohn 在 Scrum 联盟网站上的一篇文章，¹⁴我们可以使用一个称为`Scrum of Scrums`的流程：

```
“Scrum of Scrums 会议是将 Scrum 扩展到大型项目团队的一项重要技术。这些会议允许团队集群讨论他们的工作，特别关注重叠和集成的领域。想象一个完美平衡的项目，由七个团队组成，每个团队有七名成员。七个团队中的每一个都会（同时或依次）举行自己的每日 Scrum 会议。然后，每个团队会指定一个人也参加 Scrum of Scrums 会议。派谁去应由团队决定。通常，被选中的人应该是团队中的技术贡献者——程序员、测试人员、数据库管理员、设计师等——而不是产品负责人或 Scrum Master。”
```

通过使用这种技术，我们可以无限扩展 Scrum，至少在理论上是这样。

### 总结与常见误解

基本上就是这样。Scrum 是一个精益流程，对我们有极大的吸引力。其中一位作者（Rossberg）有幸在 Ken Schwaber 主持的课程中完成了他的 Scrum Master 认证，这是一次非常振奋人心的经历。不幸的是，一些客户或利益相关者会觉得 Scrum 有点模糊，所以他们不愿尝试。他们认为自己过去管理项目的方式能带来更多控制权，或许也有点害怕接受这种现代的项目管理方式。多年来，这种情况一直没有改变，尽管我们遇到越来越多的人已经看到了 Scrum 和敏捷如何帮助他们更好地管理项目。

有些人甚至认为 Scrum 中不需要文档和计划。开发人员喜欢这个想法，因为他们不想写文档，而利益相关者一想到这个就发抖。但事实远非如此。Scrum 并没有说我们不做文档或计划。恰恰相反。例如，计划每天都在进行，在每日站会期间（参见图 3-12）。文档也应该编写，但我们会剔除那些不必要的文档——那些仅仅为了文档而生成、生成后几乎无人阅读的文档。我们记录系统和项目所需的内容。我们记录代码；我们记录可追溯性，等等。

![9781430243441_Fig03-12.jpg](img/9781430243441_Fig03-12.jpg)

图 3-12. Scrum 中的计划

我们发现，有些公司仅仅因为采用迭代开发就认为自己在使用 Scrum。在很多情况下，他们修改了 Scrum 流程，以至于该流程无法帮助他们解决开发问题，而这些问题在真正的 Scrum 项目中是显而易见的。相反，他们把 Scrum 当作掩盖问题的化妆品，当项目仍然失败时，他们就会争辩说 Scrum 也不管用，我们仍然无法交付价值，或者仍然超支，等等。因此，在实施 Scrum 时，请遵循流程和框架，让组织适应 Scrum，而不是让 Scrum 流程适应组织。

那架构呢，IT 架构师喊道。难道我们不需要在开始编码之前设定架构吗？嗯，不需要！Scrum 使用了“涌现式架构”的概念，这意味着我们在第一个 Sprint 期间做一个基础架构。随着 Sprint 的持续进行，这个架构会不断演进和构建。因此，架构是随着我们的进展而涌现的，这也让我们在这方面获得了敏捷性。

当客户犹豫不决时，我们必须运用我们最具说服力的技巧，至少让他们在一个项目上进行试点，看看效果如何。我们坚信，大多数客户之后都会感到惊喜。当他们看到自己获得的产品比传统项目更能满足需求，并且在更短的时间内获得更好的投资回报率时，他们通常就会软化态度。

## 能力成熟度模型集成 (CMMI)

在继续之前，我们想就能力成熟度模型集成 (CMMI) 说几句。TFS 中流程模板的一种实现就是以 CMMI 为基础的，所以在了解微软的实现之前，你需要更多地了解 CMMI。CMMI 是一种组织可以实施流程改进并衡量流程成熟度水平的方法 ([`www.sei.cmu.edu/cmmi/`](http://www.sei.cmu.edu/cmmi/))。

CMMI 是一种流程改进方法，其目标是帮助组织在项目、部门或整个组织范围内提高绩效。该模型有助于整合传统上各自为政的组织职能，设定流程改进目标和优先级，为质量流程提供指导，并为评估当前流程提供参考点。

CMMI-DEV 包含四个过程域 (PA) 类别，每个类别有一到四个目标；每个目标由实践组成，总共有 22 个实践。这些目标和实践被称为`特定目标和实践`，因为它们描述了特定于单个过程域的活动。另一组目标和实践适用于所有过程域；这组被称为`通用目标和实践`。

## CMMI 成熟度级别

CMMI 的成熟度级别基于 Philip Crosby 的制造模型。¹⁵ 存在以下级别：

*   级别 0：不完整的过程。

*   级别 1：已执行的过程。对过程几乎没有控制。项目结果不可预测且是被动的。已执行过程的所有过程域都已实施，工作得以完成。然而，过程的规划和实施尚未完成。

*   级别 2：已管理的过程。组织已满足实施已管理过程的所有要求。工作由熟练员工根据政策执行。

*   级别 3：已定义的过程。在此级别，组织内的一套标准流程可以根据特定需求进行调整。

*   级别 4：已定量管理的过程。项目的所有方面都进行定量测量和控制。运营流程和项目流程都在正常控制范围内。

*   级别 5：已优化的过程。在此级别，项目持续改进。CMMI 级别 5 侧重于持续的过程改进以及减少常见原因变异。

### 总结

本章重点描述了一些可用于开发流程的开发框架。尽管我们建议您考虑使用 Scrum 或任何敏捷方法，但我们也在此讨论了其他方法，以便您可以进行比较并自行做出决定。

选择流程模型很重要，因为它会影响项目的结果。因此，在实施 Team Foundation Server 之前，请仔细考虑这个主题，不要仅仅因为微软提供的模板是开箱即用的就仓促使用。这些模板可以作为起点，但微软也鼓励您修改这些模板以使其适应您的组织。然而，请记住，以真正的敏捷方式，无论您选择哪种流程，都要随时准备更改和调整您的流程模板。从一个试点项目开始，然后逐步推进。

¹ Winston W. Royce, “Managing the Development of Large Software Systems,” 1970, Proceeding, ICSE ‘87 Proceedings of the 9th international conference on Software Engineering

² Steve McConnell, `Rapid Development: Taming Wild Software Schedules`, (Microsoft Press, 1996).

³ Barry Boehm, “A Spiral Model of Software Development and Enhancement,” ACM SIGSOFT Software Engineering Notes, Volume 11 Issue 4, August 1986

⁴ Rational Unified Process: Best Practices for Software Development Teams, [`www.ibm.com/developerworks/rational/library/content/03July/1000/1251/1251_bestpractices_TP026B.pdf`](https://www.ibm.com/developerworks/rational/library/content/03July/1000/1251/1251_bestpractices_TP026B.pdf).

⁵ Takeuchi and Nonacha, *Harvard Business Review*, Jan/Feb 1986, ([`www.sao.corvallis.or.us/drupal/files/The%20New%20New%20Product%20Development%20Game.pdf`](http://www.sao.corvallis.or.us/drupal/files/The%20New%20New%20Product%20Development%20Game.pdf)).

⁶ DeGrace and Stahl, “Wicked Problems, Righteous Solutions,” 1990, [`w.leanconstruction.org/pdf/RighteousSolution.pdf`](http://w.leanconstruction.org/pdf/RighteousSolution.pdf).

⁷ [www.planetrugby.com](http://www.planetrugby.com)

⁸ Jeff Sutherland，《敏捷开发：从首个 Scrum 中汲取的教训》，[`www.scrumalliance.org/resources/`](http://www.scrumalliance.org/resources/) 35，2004 年。

⁹ Ken Schwaber 与 Mike Beedle，《使用 Scrum 进行敏捷软件开发》，（Prentice Hall，2001 年）。

¹⁰ Ken Schwaber，《企业与 Scrum》，2007 年。

¹¹ 同上。

¹² 同上。

¹³ 同上。

¹⁴ ([`www.scrumalliance.org/articles/46-advice-on-conducting-the-scrum-of-scrums-meeting`](http://www.scrumalliance.org/articles/46-advice-on-conducting-the-scrum-of-scrums-meeting))

¹⁵ Philip Crosby，《质量免费：确定质量的艺术》，McGraw-Hill，1979 年。