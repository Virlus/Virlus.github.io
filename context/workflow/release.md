# 检查与发布

- 首页改版先完成本地预览，用户确认后才 push 到 remote 同步；用户尚未确认时保持本地改动，不触发线上部署。
- 使用 `corepack pnpm`，遵循 `package.json` 锁定的版本。项目通过 GitHub Actions 发布到 `https://virlus.github.io/`，当前部署分支为 `master`，工作流为 `.github/workflows/deploy.yml`。
- 修改源文件，不直接改 `dist/` 或构建生成的 `public/` 副本。独立项目站及媒体的原始目录见根目录 README；例如 `armada/`、`images/`，由 `scripts/sync-legacy-assets.mjs` 复制。
- 执行与改动相关的检查并 `corepack pnpm build`，通过本地 preview 检查所有受影响 URL，至少覆盖桌面和手机尺寸。对同一项目比对变更后的属性、链接目标、媒体来源与行为。
- 自动播放检查必须在未点击播放、未调用 `video.play()` 的情况下，将预览滚动至可见区域，确认 `paused === false`、`currentTime` 随时间增长、`muted`、`loop` 和 `playsInline` 为真。仅检查 HTML 中有 `autoplay` 不算通过；逐个 URL 验证。
- 在当前任务已有发布授权时推送，等待对应提交的 Pages 工作流成功，再逐个线上 URL 验证受影响内容。维护文档本身不提供新的发布授权。
- 用户报告页面不一致时，先检查普通 URL 的实际行为及部署提交；必要时对比带版本参数的新请求。不要未经验证便断言是缓存，也不要在实际已一致时声称修复了不存在的代码差异。若不能复现，说明已检查的 URL 和环境，再针对用户仍遇到的现象排查。
- 结果只报告实际验证过的入口；未验证项和受浏览器策略限制的播放行为应如实说明。手机尺寸模拟不能说成真实手机实测。
