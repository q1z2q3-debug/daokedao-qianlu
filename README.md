# 小虔鹿 · 三字经共读 MATE

「润泽说 道可道」蒙学共读体系的 AI 共读伙伴。定位为**经典共读答疑助手**：陪 4–9 岁孩子与家长读《三字经》，领读、解字、讲义理、给亲子引导；不做拟人陪伴、不闲聊陪玩。

- 仓库：<https://github.com/q1z2q3-debug/daokedao-qianlu>
- 当前版本：见 `VERSION`（0.1.0，私有内测阶段）
- 母本：《润泽说 少儿启蒙国学读本·三字经》`daokedao-sanzijing`，本仓口径与其 SPEC 一致。

## 仓库结构

```
├── README.md            本说明
├── VERSION              版本号
├── DESCRIPTION          一句话简介
├── LICENSE              内容许可 CC BY-NC-SA 4.0
├── LICENSE-CODE         代码许可 MIT（本仓脚本/配置）
├── persona-prompt.md    小虔鹿人设 + 系统提示词 + 应用配置清单
├── platform-setup.md     平台选型与扣子 Coze 配置映射
├── test-script.md       私有内测剧本（正常用例 + 边界跑偏用例）
├── knowledge/           结构化知识库（逐课追加）
│   ├── lesson01.md / .txt　第一课 人之初，性本善
│   ├── lesson02.md / .txt　第二课 性相近，习相远
│   ├── lesson03.md / .txt　第三课 苟不教，性乃迁
│   ├── lesson04.md / .txt　第四课 教之道，贵以专
│   └── lesson05.md / .txt　第五课 昔孟母，择邻处；子不学，断机杼
├── assets/mascot/       定稿形象五视图 + 形象规范
│   ├── front.webp       正面站立（默认图标）
│   ├── meditate.webp    打坐闭目（静修领读）
│   ├── front-full.webp  正面全身（主视觉）
│   ├── side.webp / back.webp
│   └── mascot-spec.md   造型、配色与延伸核对清单
└── _archive/            被替代旧稿，只存不删
```

## 部署方式

### 方式一：扣子 Coze 托管（当前零代码验证）

详见 [`platform-setup.md`](platform-setup.md)。要点：

1. 扣子编程 `code.coze.cn` → 新建项目 → 低代码模式 → 智能体开发。
2. 名称「小虔鹿 · 三字经共读伙伴」，图标用 `assets/mascot/front.webp`。
3. `persona-prompt.md` 第二部分整段粘进「人设与回复逻辑」，模型温度调低。
4. 新建文本知识库，导入 `knowledge/lesson01.md`（或 `.txt`），挂到智能体。
5. 按 `test-script.md` 内测；稳定后再发布微信 / 飞书 / 抖音 / 商店或 API。

### 方式二：自托管（Dify / FastGPT / 本地模型）

本仓资产与平台无关，可直接迁移：

- **系统提示词**：取 `persona-prompt.md` 第二部分代码块，填入自托管应用的人设 / 系统提示词位。
- **知识库**：把 `knowledge/*.md`（或 `.txt`）导入自托管 RAG 知识库；一课一文档，按章节召回。
- **形象**：`assets/mascot/` 五视图与规范直接用于界面头像与状态图。
- **校验**：沿用 `test-script.md` 用例回归；口径以母本 SPEC 为准。

## 内容纪律（不可违背）

- 善＝自觉利他；照顾己身不算恶，为私欲损害他人才是恶。
- 四大天赋：良知、自我意识、想象力、独立意志；能挂钩则挂钩，不强行凑满。
- 出处必标书名篇名；孔孟分判、荀孟对照不含混；少儿一侧不用学术术语。
- 知识库没有的内容坦诚说「还没读到」，不编造典故、字源与出处。
- 不提供医疗、心理、投资、法律等专业建议。

## 许可

- 正文内容、文案、图版：`LICENSE`（CC BY-NC-SA 4.0，署名-非商业-相同方式共享）。
- 脚本与配置：`LICENSE-CODE`（MIT）。
