# 开拓者 Skill 集

面向 TBQ3 / TB 语言的 Codex skills，用于策略生成、代码审查和文档检索。

## Quickstart（30 秒 setup）

运行 skills 安装器：

```bash
npx skills@latest add itsadrianxv/tradeblazer_skills
```

选择你要安装的 skills。首次安装建议至少选择入口 skills：

- `setup-tradeblazer`
- `tb-core`
- `tb-review`

如果你主要写策略或查文档，也建议一并选择：

- `tb-bar-strategy`
- `tb-doc-index`
- `tb-syntax`

在你的 coding agent 里运行：

```text
/setup-tradeblazer
```

它会询问：

- 你主要使用 TB skills 做什么：写策略、审查策略、查文档，还是组合使用。
- 你常用的 TB 任务类型：Bar 策略、事件驱动、指标/Plot、函数查询等。
- 你希望把生成的策略说明、审查记录或参考文档保存在哪里。

完成后就可以直接让 agent 使用 `tb-core` 处理 TBQ3 / TB 语言任务。

## Skills

- `setup-tradeblazer`：首次安装后的偏好设置入口。
- `tb-core`：TBQ3 总控入口，按任务类型路由到合适文档和专家 skill。
- `tb-review`：以交易正确性为重点审查 TBQ3 / TB 语言代码。
- `tb-bar-strategy`：生成或修改 TB Bar 策略时使用。
- `tb-doc-index`：按需检索 TB 语言基础和函数文档。
- `tb-syntax`：解释 TB 语言语法、变量、参数、控制结构等基础机制。

## Docs

文档位于 `docs/` 目录下，包含 TB 语言基础和函数文档。使用时优先通过 `tb-core` 按需检索，不建议一次性加载全部文档。
