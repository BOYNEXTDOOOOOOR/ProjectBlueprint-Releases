# 项目蓝图 · Project Blueprint

项目蓝图是一款 Windows 桌面应用，用来把业务需求画成流程图。连线标明每一步把什么交给下一步。打开模块，可以继续写清判断规则、异常情况和验收标准，再把已确定的内容交给 AI 细化或导出为开发方案。

**[下载 Windows x64 桌面版](https://github.com/BOYNEXTDOOOOOOR/ProjectBlueprint-Releases/releases/latest)**　·　[查看版本记录](https://github.com/BOYNEXTDOOOOOOR/ProjectBlueprint-Releases/releases)　·　[打开原图选搭长图](screenshots/styling-overview.png)

## 租赁门店 · 一份需求，两项计算

顾客想租什么、租多少、哪天取还？这三个信息只需整理一次。沿着两条线看，库存模块用它们判断租期内够不够用，价格模块用它们计算费用。两项计算可以独立进行。

![租赁需求把商品、数量和租期分别传给库存计算与价格计算](screenshots/rental-flow.png)

<details>
<summary><strong>展开看库存模块的五问</strong>　怎样区分「库存不足」和「库存待核实」？</summary>

上游给出了租赁需求，库存计算还需要库存量和时段占用记录。缺少记录时标记为「待核实」。确认库存不足时，结果要列出哪种商品、哪段时间、缺多少。

![租赁库存计算的输入与前提、职责与规则、输出与验收、运行与异常、交互与展示](screenshots/rental-stock.png)

</details>

## 原图选搭 · 找到使用同一份配置的模块

修改 AI 服务配置前，先看哪些步骤会受影响。选中左侧的「公共 AI 服务配置」，就能看到产品识别、单品识别、搭配条件和穿搭推荐这四处用法。列表还区分了直接承接和公共引用。

![原图选搭画布中，公共区域列出了 AI 服务配置的四个使用方](screenshots/styling-shared-ai.png)

<details>
<summary><strong>展开看原图选搭的全局流程长图</strong>　从产品信息、服饰素材到人工确认和交付</summary>

产品信息可以来自图片识别或手填。服饰素材经过归类和审核后，才进入筛选穿搭的流程。图中标为「二期」的联网补充属于规划内容。

![展开三个业务组，查看模特图和穿搭原图如何汇入人工确认，再按类别交付](screenshots/styling-overview.png)

</details>

## 商品图制作 · 对照同一张图上的两条路线

切换「功能高亮」，蓝线会标出当前路线。左图展示素材合格后怎样制作、复核和交付，组内保留了返工回路。右图展示素材无法使用时，流程在哪里转向补图。

| 审核通过，交付成品 | 素材不合格，退回补图 |
| :---: | :---: |
| [![高亮图片制作组、人工复核与交付成品](screenshots/image-approved.png)](screenshots/image-approved.png) | [![高亮检查素材后退回补图的路线](screenshots/image-resubmit.png)](screenshots/image-resubmit.png) |

图纸记录的是设计阶段的业务关系。对应的应用演示可见 [纸舟租赁管理](https://github.com/BOYNEXTDOOOOOOR/zhizhou-rental) 和 [原图选搭（部分展示版本）](https://github.com/BOYNEXTDOOOOOOR/yuantu-styling-desk)。
