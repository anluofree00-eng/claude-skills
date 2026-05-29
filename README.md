# claude-skills

我自己写的 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skills 集合。

## 安装

把想用的 skill 目录复制（或软链）到 `~/.claude/skills/` 下即可：

```bash
git clone https://github.com/<your-username>/claude-skills.git
ln -s "$(pwd)/claude-skills/learn-repo" ~/.claude/skills/learn-repo
```

Claude Code 启动后会自动加载该目录下所有 skill。

## Skills

### [learn-repo](./learn-repo)

陪新人逐步读懂一个陌生代码仓库。互动式逐步引导，一次只讲一个概念，每讲完检查理解，把进度落到 `.learn-repo/` 下的 `roadmap.md`、`architecture.md`、`notes.md` 三个文件里。

适用场景：实习生 / 新人被甩了一个仓库，自己看一头雾水。

触发词：`帮我看懂这个仓库`、`带我读这个项目`、`help me onboard to this codebase`、`/learn-repo`。

## License

MIT
