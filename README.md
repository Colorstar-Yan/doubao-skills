# skills-repo

共创技能库。云主机上的 `skill-router` 技能按需从这里拉取纯文本技能，不常驻本地。

## 结构

```
skills-repo/
├── README.md          本说明
├── index.md            技能清单（路由先读这个）
└── skills/
    └── <技能名>/
        ├── SKILL.md
        └── 附件（模板、清单等纯文本）
```

## 约定

- 每个技能一个文件夹，名字用小写英文加连字符。
- `SKILL.md` 开头必须有 `name:` 和 `description:` 两行元信息。
- 只放纯文本：`.md` `.txt` `.json` `.yaml`。不放可执行脚本。
- 改完 `index.md` 同步更新登记行。

## 待办

- [ ] 在 GitHub 建空仓库
- [ ] 把本目录 push 上去
- [ ] 回填 `skill-router/SKILL.md` 里的远端地址
