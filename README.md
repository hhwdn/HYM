# 薅羊毛工作台

作者：hhwdn

采集免费/大额优惠资源，价值分排序展示，状态推进、断点续领与已薅记账。

## 功能
- 六类目筛选（AI额度/算力云服/域名建站/软件限免/赚钱赏金/生活优惠）+ 全文搜索
- 价值分排序、截止倒计时、门槛标签、详细介绍
- 状态流水线：在架 → 进行中 → 已薅 / 忽略
- 卡点/下一步字段，断点续领不重做已完成步骤
- JSON 导入导出

## 安装与部署

零依赖，两种跑法任选：

```bash
# 方式一：直接打开
open index.html        # 或双击 index.html

# 方式二：本地服务器（需要 Node.js）
npm start              # 然后访问 http://localhost:8080
# 或指定端口：node server.js 3000
```

部署到任意静态托管（GitHub Pages / Vercel / Netlify / 自己的服务器）：
把本目录文件全部上传即可，无构建步骤。

## 数据与隐私

- 所有数据只存在你自己浏览器的 `localStorage`，不上传任何服务器。
- 支持 JSON 导出/导入备份。
- 仓库内不含任何个人数据、账号或密钥；示例条目均为虚构示例。

## 目录结构

```
index.html    # 应用本体（HTML+CSS+JS 单文件）
server.js     # 零依赖静态服务器（可选）
package.json
LICENSE       # MIT
```

## License

MIT，见 [LICENSE](LICENSE)。
