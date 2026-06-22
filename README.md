# sync-skill-to-github-gitlab

一个用于把本地 Codex 技能目录发布或同步到 GitHub 和 GitLab 的技能。

## 功能

- 将任意本地 Codex 技能目录整理为独立发布仓库。
- 配置 GitHub 和 GitLab 两个远程仓库。
- 推送技能到两个代码托管平台。
- 同步线上修改过的 `README.md`、`LICENSE` 等文件。
- 处理 GitHub / GitLab 分叉、冲突和认证问题。
- 验证本地分支、GitHub 分支、GitLab 分支是否指向同一提交。

## 主要文件

- `SKILL.md`：技能说明和完整同步流程。
- `agents/openai.yaml`：Codex 技能显示信息。

## 适用场景

当你有一个本地技能目录，例如：

```text
C:\path\to\.codex\skills\my-skill
```

并希望把它同步到：

```text
https://github.com/<owner>/<repo>
http://code.ihep.ac.cn/<namespace>/<repo>
```

就可以使用这个技能。

## 基本流程

1. 确认源技能目录和发布目录。
2. 复制 `SKILL.md`、`agents/`、`scripts/`、`references/`、`assets/`、`vendor/` 等必要文件。
3. 初始化独立 git 仓库。
4. 添加 GitHub 和 GitLab remotes。
5. 推送到两个远程。
6. 拉取线上修改并解决冲突。
7. 验证两个远程同步状态。

详细步骤见 `SKILL.md`。
