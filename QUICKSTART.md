# 一键部署（新手选一条）

## 路径 A：部署到 Muse（功能最全，推荐）
1. 打开 [MUSE_PROMPT.md](MUSE_PROMPT.md)，复制里面整段指令。
2. 粘贴发给你的 Muse，等它建好工作台并配好定时任务。
3. 按它提示确认：采集间隔、注册邮箱策略、绑卡底线。完成。

## 路径 B：本地打开（零安装）
下载仓库 ZIP 解压，双击 `index.html`。数据存浏览器，适合先体验界面。

## 路径 C：部署到网上（静态托管）
- GitHub Pages：仓库 Settings → Pages → Branch 选 main → Save，等 1 分钟打开给出的网址。
- Vercel/Netlify：Import 本仓库，Framework 选 Other，无构建命令，Deploy。
静态版无自动采集/一键领取，条目手动添加或 JSON 导入；要全功能走路径 A。

## 第一次使用检查
- [ ] 榜单能打开、类目筛选和搜索可用
- [ ] 手动加一条测试条目，改状态到已薅，刷新后还在
- [ ] 导出 JSON 备份一次
