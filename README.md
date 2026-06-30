# 跨境电商一键选品

一个面向美区 TikTok Shop AI 带货场景的 Codex skill。

这个 skill 会做完整流程：

1. 搜集当天更可能出单的美区热门产品
2. 输出产品卖点、价格、三方比价和来源链接
3. 直接为每个产品生成纯色背景三视图
4. 自动整理成图在前、信息在后的 Markdown 报告

## 适用场景

- 美区 TikTok Shop 联盟带货
- AI 批量做短视频
- 需要每天更新选品
- 需要产品三视图素材做封面、分镜、视频脚本

## 安装到 Codex

这个仓库是按 Codex skill 的目录结构整理的。

如果你的 Codex 环境已经有 `skill-installer`，可以直接让智能体安装：

```text
Install the skill from this GitHub URL:
https://github.com/<your-username>/<your-repo>/tree/main/skills/cross-border-ecom-one-click-pick
```

或者明确一点：

```text
Use $skill-installer to install this skill from:
https://github.com/<your-username>/<your-repo>/tree/main/skills/cross-border-ecom-one-click-pick
```

安装完成后，通常需要重启 Codex 才能识别新 skill。

## 调用方式

安装后可以这样调用：

```text
Use $cross-border-ecom-one-click-pick to find today’s best US TikTok Shop products, generate a three-view image for each one, and package everything into a Markdown report with the image shown before each product’s selling points and prices.
```

也可以直接中文说：

```text
用 跨境电商一键选品，帮我找今天美区 TikTok Shop 最适合 AI 带货、最容易出单的 5 个产品，并给每个产品生成三视图，再整理成文档。
```

## 仓库结构

```text
skills/
  cross-border-ecom-one-click-pick/
    SKILL.md
    agents/
      openai.yaml
    references/
      report-template.md
      source-map.md
```

## 关于 Claude 等其他智能体

这个仓库目前是按 **Codex skill** 结构组织的，所以对 Codex 最友好。

对于 Claude 或其他智能体：

- 它们不一定支持 Codex 的 skill 安装机制
- 但仍然可以把这个仓库当成“可读的 agent workflow”来使用
- 如果目标是跨平台一键安装，通常需要再分别适配对应平台的 agent / prompt / tool 规范

换句话说：

- 对 `Codex`：这是可安装 skill
- 对 `Claude`：这是可复用工作流，但不保证原生一键安装

## 发布建议

发布到 GitHub 时，建议：

1. 仓库名就叫 `cross-border-ecom-one-click-pick`
2. 保持 `skills/cross-border-ecom-one-click-pick` 这个路径不变
3. 上传后把上面的 GitHub 链接里的 `<your-username>` 和 `<your-repo>` 换成真实地址

