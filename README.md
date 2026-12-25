# LED Korean Translation

面向 LED 显控工程师、FAE 和软件本地化人员的中译韩 Agent Skill。收录 **197 项**中韩术语及常用表达，适用于控制软件界面、产品规格书和现场技术支持。

LED 전광판 제어 소프트웨어의 UI, 제품 규격서, 현장 기술 지원 문서를 중국어에서 한국어로 번역할 때 사용하는 용어집과 작업 지침입니다.

[中韩术语表](references/glossary.md) · [技能入口](SKILL.md) · [NovaStar PDF 导出偏好](references/novastar.md)

## 韩文技术写作与审校

[润色规范](references/korean-style.md) 区分规格书、UI、状态表和现场报告。初译后先独立审读韩文，再回查技术条件、公司名称和已确认术语。可选的 [规格书检查规则](references/spec-review.json) 与 pdf-layout-translation 的 review.py audit 兼容。单独使用本技能时直接按规范审校，无需安装 PDF 工具。

## 使用示例

将下面的请求发给能够读取项目文件的 Agent。

> 使用 led-ko-translation 审校这组 UI 标签。按术语表区分操作和故障现象，保留键名、占位符及设备型号。

| 中文 | 韩文 | 场景 |
| --- | --- | --- |
| 画面冻结 | 화면 정지 | 用户主动冻结输出 |
| 卡死 | 프리징 현상 | 软件失去响应 |
| 配屏 | 화면 설정 | 设置屏体参数 |
| 连屏 | 화면 연결 | 配置箱体连接关系 |
| 走线方式 | 연결 순서 | 指定接收卡连接顺序 |

> 使用 led-ko-translation 将这份规格书译成韩文。保留引脚编号、信号名、技术参数和图纸，列出原文中需要核实的差异。

## 安装

在目标项目根目录运行以下命令，将技能安装到项目的共享技能目录。

```sh
git clone https://github.com/anzhi0708/led-ko-translation.git .agents/skills/led-ko-translation
```

也可以下载源码，解压后将包含 `SKILL.md` 和 `references/` 的目录命名为 `led-ko-translation`，放入 Agent 的技能目录。使用 Codewhale 或 Goose 时，可将该目录放在用户主目录的 `.agents/skills/` 下供多个项目使用。重新打开会话，确认技能已被发现。

| 工具 | 手动加载 |
| --- | --- |
| Codewhale | `/skill led-ko-translation` |
| Goose CLI | `/skills led-ko-translation` |
| Codex | 在请求中使用 `$led-ko-translation` |

## 使用范围

- 译法反映项目用语偏好。与已发行软件对照时，请核实对应版本的实际标签。多种译法并存时，同一功能保持一致。
- 只有 NovaStar 韩文 PDF 使用专用导出偏好。署名由使用者指定。排版、字体嵌入及元数据检查依赖宿主提供的文档工具。
- 扩充术语时，先提取候选词并分轮确认。发布前移除客户信息、内部项目名称和本地路径。
- 本项目为独立整理的翻译参考资料，未获厂商官方认证。
