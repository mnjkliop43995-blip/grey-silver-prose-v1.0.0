# 灰银旅记 · 正文美化在线版 v1.0.0

在 SillyTavern 的正则扩展里导入 `grey-silver-prose-v1.0.0.json`。启用在线版前，先停用旧的正文美化规则，避免两条规则同时处理同一楼层。刷新已有楼层即可试用。

从离线版迁移时，可以复制原「玩家自定义区」里的 CSS 和 JavaScript 到新规则对应的位置。美化面板继续读取同一酒馆地址、同一浏览器里已有的偏好。线上加载失败时，刷新楼层重试，或停用在线版并启用原离线版。

## 版本怎么锁

- v1.0.0 使用独立公开仓库 `grey-silver-prose-v1.0.0`。导入文件只读取提交 `a150252bd8691cebb79088a06cbf17eff7540e31` 中的 `renderer.html`，并核对 SHA-384 文件指纹。
- jsDelivr 读不到时，浏览器改读 GitHub Raw 上同一提交的同一个文件。两个地址均失败时，楼层会给恢复提示。
- 后续每次发新版都新建版本仓库、生成新的导入文件。玩家手动导入和启用新版。旧版仍指向自己的固定提交。
- 原渲染页面的外部配图链接沿用原样。这些图片仍受原图床可用性影响。

[GitHub 仓库](https://github.com/mnjkliop43995-blip/grey-silver-prose-v1.0.0) · [固定渲染提交](https://github.com/mnjkliop43995-blip/grey-silver-prose-v1.0.0/commit/a150252bd8691cebb79088a06cbf17eff7540e31)
