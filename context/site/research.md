# 论文列表与媒体

- 首页统一为 Research，展示全部研究，不再区分 Selected publications 和 All Publications，也不通过卡片高亮标记 selected。导航直接链接 `/#research`；旧 `/publications/` 入口重定向到该部分。
- 所有研究列表按时间倒序排列（年份、月份；同月按 `main.bib` 顺序），不按是否 selected 或作者排名排序。VaM 目前是最新研究，保持首位；有更新工作时按实际时间调整。
- 论文直接展示标题、作者与会议信息、简介和普通文字链接。简介不需要点击展开。
- 首页 Research 和 Projects 列表的每篇论文标题都使用普通标题文字，保留标题字号、字重和默认前景色。标题本身不加链接，不使用酒红色链接样式。下方 Project、Paper、Code、Blog 等资源链接保留，遵循[文字链接规则](links.md)。
- 首页 Research 左侧所有图片和视频直接按自身比例展示，不加外边框、底色或固定比例的大框。
- 不增加论文标签、标签筛选、BibTeX 复制、邮箱复制等冗余操作。
- 项目卡片中的视频预览静音、自动、循环、行内播放：`autoplay muted loop playsinline`，保留手动暂停能力。ARMADA 使用 `previewvideo` 字段；此规则适用于所有同用途项目预览，不限于 ARMADA。
