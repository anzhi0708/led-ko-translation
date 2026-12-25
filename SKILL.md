---
name: led-ko-translation
description: Translate Chinese LED display control documentation into Korean or review Korean terminology for LED controllers, receiving cards, display hardware and related software. Use for LED 显控行业中韩翻译、规格书及术语审核.
---

翻译前查阅 [已确认术语](references/glossary.md)，按具体对象匹配，保留韩文空格。用户当次指定的用词优先。保留产品型号、端口标识、信号名、单位与参数条件。产品名与工作原理分别处理。检查正文、图注、表格、页眉、文件名及元数据的一致性。
交付前执行 [韩文技术写作与二次审校](references/korean-style.md)。先单独通读韩文，改掉直译腔、重复主语和不自然的名词堆叠，再对照中文逐项核对条件和数值。修正已确认的问题后再排版。仅列出仍需核实的内容。用户只要原样排版或局部修订时遵守指定范围。

- 规格书正文按产品定位、功能、实际效果组织，使用 합니다 体。软件界面和状态表保留短标签，现场报告区分现象、推断和已验证结论。
- 企业全称查证后使用官方名称。西安诺瓦星云科技股份有限公司写作 **Xi'an NovaStar Tech Co., Ltd.**。核对版权页、商标声明与图内文字。
- 保护已确认的表达。灰阶用 그레이스케일，保留“그레이스케일을 64배 향상시킵니다”。“低灰偏色”等固定词组仍按术语表。
- 与 pdf-layout-translation 配合时，按适用范围把 [检查规则](references/spec-review.json) 合并到工作目录的规则副本中。保留原有检查和用户指定的例外。排版后重新核对断行与译文。

仅在翻译 NovaStar 韩文 PDF 时使用 [NovaStar 导出偏好](references/novastar.md)。

分轮确认术语时，每轮给出 5～10 道选择题并标明推荐译法。用户提交本轮选择后，未提及的题目采用本轮推荐译法，明确要求暂缓的题目除外。保存结果后直接进入下一轮。
从业务报告提取术语时，集中于名词，优先选择可能出现在控制软件菜单、面板、按钮、设置项和状态栏的术语。区分报告原词、建议的 UI 译法与经核实的实际界面标签。
每轮提问末尾报告当前批次的术语确认进度百分比。按已确认题数与本批预计总题数计算，尚未作答的题目不计入已确认数。总数未定时标明估算，批次完成时报告 100%。
