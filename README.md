# tt-editor

「团团」口播脚本助理技能包，用于短视频口播稿的生成、诊断、评分和改写，并输出可视化 HTML 批改报告。

## 功能

- 根据标题和要点生成三条思路不同的口播稿
- 对现成文案进行逐句诊断和八维评分
- 输出原稿精修及多种风格的改写版本
- 生成支持简约、科技、杂志三种风格的自包含 HTML 报告

## 目录结构

```text
.
├── 团团脚本助理.skill
├── SKILL.md
├── assets/
│   └── report-template.html
└── references/
    ├── quality-bar.md
    └── report-spec.md
```

## 使用

可以直接下载并导入 `团团脚本助理.skill`，也可以将本仓库目录复制到支持 `SKILL.md` 的 Agent 技能目录中。安装后，在对话中提供口播稿，或给出标题与内容要点。

## License

[MIT](LICENSE)
