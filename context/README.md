# Virlus 个人主页维护索引

本目录是个人主页长期规则的统一来源。先读[跨页面一致性](workflow/routes.md)和[检查与发布](workflow/release.md)，再按任务查阅相关分支。

## 站点

- [首页与个人资料](site/homepage.md)
- [文字链接及主题色](site/links.md)
- [论文标题、排序及媒体](site/research.md)

## 项目

- [论文与独立项目页](projects/papers.md)
- [未公开项目的本地调试](workflow/private.md)

## 维护约定

用户提出新的长期要求时，在同一任务中更新对应分支，替换过时内容。新增主题时建立子目录或文档并在此登记。不要在会话记忆、AGENTS.md 或技能中另存一套规则。只有独立且可复用的新工作流程才另建技能并在根目录 AGENTS.md 登记。

变更后检查索引及相对链接。若改动 [维护技能](../.agents/skills/virlus-homepage-maintenance/SKILL.md)，用 skill-creator 的 quick_validate.py 验证，并确认本机已有的技能符号链接仍能访问仓库版本。
