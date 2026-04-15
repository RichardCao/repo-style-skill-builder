# repo-style-skill-builder

`repo-style-skill-builder` 是一个 Codex skill，用来把一个 GitHub 仓库研究成一个可复用的 style skill。

它的目标不是只生成一份分析报告，而是完成一整套闭环：

1. 抓取仓库的完整证据集
2. 联合分析 issues、commits、代码、测试和文档
3. 提炼 maintainer 可迁移的项目治理风格
4. 基于这些证据生成新的 style skill

## 这个 skill 接受什么输入

最小输入可以只有一个 GitHub 仓库链接，例如：

```text
https://github.com/<owner>/<repo>
```

当只提供 repo URL 时，这个 skill 的预期行为是：

- 克隆仓库
- 抓取全量 issues
- 导出全量 commits
- 提取相关代码、测试和文档
- 物化本地工作区 artifacts
- 建立证据矩阵与风格抽象
- 生成一个新的可复用 style skill

## 仓库结构

这个发布仓库把 repo 级文档放在根目录，把真正的 skill payload 放在 `skill/` 下面。这样仓库可以有 README 和 LICENSE，同时不污染 skill 本体目录。

```text
repo-style-skill-builder/
  README.md
  LICENSE
  .gitignore
  skill/
    repo-style-skill-builder/
      SKILL.md
      agents/openai.yaml
      references/
```

## 安装

把下面这个目录复制到你的 Codex skills 目录中：

```text
skill/repo-style-skill-builder
```

例如：

```bash
mkdir -p "$HOME/.codex/skills"
cp -R skill/repo-style-skill-builder "$HOME/.codex/skills/"
```

## 使用方式

安装完成后，可以直接这样调用：

```text
Use $repo-style-skill-builder to analyze this repository end-to-end and generate a reusable style skill from the maintainer's management patterns.
```

也可以直接给一个仓库链接：

```text
这是 GitHub 链接：https://github.com/<owner>/<repo>
你自己先抓全量 issues、commits 和代码，再分析作者怎么管理项目，最后生成一个 style skill。
```

## License

MIT，见 [LICENSE](LICENSE)。
