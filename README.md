# doubao-skills

共创技能库。云主机本地只保留一个 `skill-router` 导航技能，其余技能放在本仓库，用到时按 raw 地址拉取。

- 仓库：`https://github.com/siyan2026/doubao-skills`（Public）
- raw 根：`https://raw.githubusercontent.com/siyan2026/doubao-skills/main/`

## 结构

```
doubao-skills/
├── README.md            本说明
├── index.md             技能清单（路由先读这个）
├── 应急清单.md           GitHub 账号被入侵后的处置（代理版 + 人话版）
└── skills/
    └── <技能名>/
        └── SKILL.md
```

## 云主机每次新会话的第一件事

云主机的技能目录 `.skills` 指向 `/runtime/skills`，属于镜像层，每次新实例会被重置。所以每次开会话，先跑一次恢复脚本：

```bash
bash /home/user/Doubao/restore-skills.sh
```

这个脚本把 `/home/user/Doubao/skills-cache/` 下的技能复制回会话技能目录。持久盘上的副本才是权威。

## 技能怎么写

- 一人一个文件夹：`skills/<技能名>/SKILL.md`
- 名字用小写英文加连字符
- `SKILL.md` 开头两行必须是 `name:` 和 `description:`
- `description` 要写清楚"什么时候该用"，路由靠它匹配
- 只放纯文本：`.md` `.txt` `.json` `.yaml`。不放二进制、不放可执行脚本
- 新增或删除技能后，同步更新 `index.md`

## 安全约定

1. token、密码、私钥不得入库
2. 不写个人隐私：手机号、学号、本机绝对路径、身份证、家庭住址
3. 技能正文里不要让代理去读凭据文件、上传本地文件、执行系统命令
4. 仓库保持 Public 只放通用内容；含敏感信息的另开 Private 仓库

## 备份

三份副本：GitHub 一份、云主机持久盘一份、本地移动硬盘一份。

## 维护记录

- 2026-11-30：仓库建立并 push 骨架；补 `应急清单.md`；重建 `skill-router` 并登记进 `index.md`；新增恢复脚本 `restore-skills.sh`
