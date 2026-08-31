# 需求规格梳理

本仓库同时提供 `requirements-rewriter` 技能，用于在不改变业务含义的前提下重组和精简已有需求 Markdown。

以产品经理/使用者的需求描述为主要依据，结合可选原型，识别页面、功能、控件、业务规则、交互、状态、权限、数据和异常边界，生成结构化、可研发、可测试的需求规格说明。

## 适用场景

- 根据产品经理/使用者的需求描述（必要时参考原型）拆解页面和功能；原型不一定正确，冲突时以需求描述为准。
- 从业务需求中提取业务规则、字段规则和异常边界。
- 将交互行为、状态流转和权限分配整理为可研发规格。
- 生成面向研发和测试人员的需求规格说明，既能落地实现，也能据此编写用例和验证。
- 对输入素材没有提供的规则统一标记为“待产品确认”。产物面向研发和测试人员。

## 核心能力

- 页面与模块识别
- 功能拆解
- 输入与选择控件识别
- 字段长度、范围、必填、格式和校验规则提取
- 交互前后效果分析
- 业务状态与状态流转分析
- 多角色权限矩阵输出
- 异常结果、用户提示和恢复方式整理
- 数据来源、去向和展示规则整理
- 需求完整性校验

## 使用方式

将原型、业务需求、页面截图、流程描述、聊天记录或补充说明提供给需求梳理技能。技能会依次完成：

```text
原型/业务需求
  → 页面识别
  → 功能拆解
  → 业务规则提取
  → 交互与状态分析
  → 数据/字段规则
  → 异常边界
  → 验收标准
  → 需求规格说明
  → 完整性校验
```

## 安装到 Codex

将本仓库目录复制或链接到本机的 Codex 技能目录：

```text
$CODEX_HOME/skills/requirement-refiner/
```

至少需要保留以下文件和目录：

- `SKILL.md`
- `agents/openai.yaml`
- `references/`

安装后重新打开 Codex 或刷新技能列表，即可使用“需求梳理”技能。具体加载方式以当前 Codex 环境为准。

### requirements-rewriter

```text
requirements-rewriter/
├─ SKILL.md
├─ agents/
│  └─ openai.yaml
└─ references/
   └─ rewrite-guidelines.md
```

安装 `requirements-rewriter` 时，将该目录复制或链接到：

```text
$CODEX_HOME/skills/requirements-rewriter/
```

该技能默认生成原文件名加 `-人工友好版.md` 的新文档，不覆盖原文。

## 目录结构

```text
├─ SKILL.md
├─ agents/
│  └─ openai.yaml
└─ references/
   ├─ workflow.md
   ├─ extraction-rules.md
   ├─ output-template.md
   ├─ validation-checklist.md
   └─ examples/
      ├─ example-requirement.md
      ├─ example-with-prototype.md
      └─ example-with-unknown-rules.md
```

| 文件 | 用途 |
|---|---|
| `SKILL.md` | 技能入口、核心原则和总工作流 |
| `references/workflow.md` | 从输入素材到需求规格说明的处理阶段 |
| `references/extraction-rules.md` | 控件、字段、交互、状态、权限和异常规则 |
| `references/output-template.md` | 需求规格说明的默认输出结构 |
| `references/validation-checklist.md` | 交付前完整性校验清单 |
| `references/examples/` | 正常、原型驱动和未知规则处理示例 |

## 关键约束

1. 不把原型中没有展示的业务规则当作已确认需求。
2. 识别到输入、数字、日期、选择或上传控件时，必须生成对应字段规则。
3. 多角色或细粒度权限场景必须使用权限矩阵。
4. 有业务状态时必须描述状态流转，不能只罗列状态名称。
5. 异常场景必须说明系统结果、用户提示和恢复方式。
6. 按钮、链接、开关等交互控件必须说明操作前条件和操作后效果。
7. 原始素材未提供的信息统一标记为“待产品确认”，不自行编造。
8. 正式需求规格说明末尾必须包含待产品确认项和完整性校验。

## 示例

- [完整需求规格说明示例](references/examples/example-requirement.md)
- [原型驱动示例](references/examples/example-with-prototype.md)
- [未知规则处理示例](references/examples/example-with-unknown-rules.md)

## 贡献

欢迎提交规则补充、示例改进和问题反馈。提交前请阅读[贡献指南](CONTRIBUTING.md)，涉及安全问题请阅读[安全策略](SECURITY.md)。

## 许可证

本项目采用 MIT 许可证，详见 [LICENSE](LICENSE)。
