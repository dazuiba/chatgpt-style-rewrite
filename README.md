# ChatGPT Style Rewrite

一套给 Codex / Claude Code 之类 coding agent 用的共享写作路由规则。

它解决的问题很简单：

- 你希望 agent 在所有项目里先遵循同一套全局输出风格。
- 你又希望每个项目仍然可以保留自己的本地 `CLAUDE.md` 规则。
- 你不想在每个仓库里重复维护一整份长篇 `AGENTS.md`。

这个仓库把“共享 router”单独提出来，放在用户目录统一复用；各个子项目只需要放一份很短的 `AGENTS.md` wrapper。

## 目录说明

- `AGENTS.md`
  - 用户级共享 router。
- `docs/output-style-short.md`
  - 默认短格式输出风格。
- `docs/output-style-long.md`
  - 长文档输出风格。

## 这套东西怎么工作

设计分两层：

1. 用户级共享规则放在 `~/AGENTS.md`
2. 项目级具体规则放在各项目自己的 `CLAUDE.md`

子项目里的 `AGENTS.md` 只做一件事：先引用 `~/AGENTS.md`，再要求 agent 读取当前项目本地的 `CLAUDE.md`。

这样做的结果是：

- 全局输出风格只维护一份
- 每个项目仍然可以定义自己的上下文、工作流、技术栈和限制
- 子项目里的 `AGENTS.md` 保持极短，容易审阅，也容易统一替换

## 安装方式

推荐直接把这个仓库放到：

```bash
~/dev/github/chatgpt-style-rewrite
```

然后在 Home 目录建立两个软链：

```bash
ln -s ~/dev/github/chatgpt-style-rewrite/AGENTS.md ~/AGENTS.md
ln -s ~/dev/github/chatgpt-style-rewrite/docs ~/docs
```

这样共享 router 和输出风格文件就都挂到了用户目录下。

## 子项目怎么引用

每个项目目录放一个很短的 `AGENTS.md`：

```md
# AGENTS.md

Follow `~/AGENTS.md` as the shared router, then read the local `CLAUDE.md`.
```

含义是：

- 先使用 Home 目录那份共享 router
- 再读取当前项目自己的 `CLAUDE.md`

因此，一个项目只需要维护自己的 `CLAUDE.md`，不需要重复维护整套输出风格规则。

## 适合什么场景

- 你有多个仓库，希望 agent 的回答风格一致
- 你希望不同项目保留自己的本地规则
- 你想让 `AGENTS.md` 变成一个很薄的入口层，而不是一堆重复内容

## 最小示例

Home 目录：

```text
~/AGENTS.md -> ~/dev/github/chatgpt-style-rewrite/AGENTS.md
~/docs -> ~/dev/github/chatgpt-style-rewrite/docs
```

某个项目目录：

```text
my-project/
├── AGENTS.md
└── CLAUDE.md
```

其中 `my-project/AGENTS.md` 内容就是：

```md
# AGENTS.md

Follow `~/AGENTS.md` as the shared router, then read the local `CLAUDE.md`.
```

这样 agent 先拿到共享写作规则，再拿到这个项目自己的开发规则。
