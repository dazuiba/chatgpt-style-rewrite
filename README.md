# ChatGPT Style Rewrite

给 coding agent 复用的一套共享 `AGENTS.md` + `docs/` 写作规则。

## 1. Home 目录示例

把这个仓库放在：

```text
~/dev/github/chatgpt-style-rewrite
```

然后在 Home 目录放两个软链：

```text
~/AGENTS.md -> ~/dev/github/chatgpt-style-rewrite/AGENTS.md
~/docs -> ~/dev/github/chatgpt-style-rewrite/docs
```

Home 下最终结构看起来是这样：

```text
~
├── AGENTS.md -> ~/dev/github/chatgpt-style-rewrite/AGENTS.md
├── docs -> ~/dev/github/chatgpt-style-rewrite/docs
└── dev/github/chatgpt-style-rewrite
    ├── AGENTS.md
    └── docs
        ├── output-style-short.md
        └── output-style-long.md
```

## 2. 项目目录示例

项目里只需要：

```text
my-project/
├── AGENTS.md
└── CLAUDE.md
```

其中 `my-project/AGENTS.md` 内容：

```md
# AGENTS.md

Follow `~/AGENTS.md` as the shared router, then read the local `CLAUDE.md`.
```

`my-project/CLAUDE.md` 里放这个项目自己的规则。
