# jiangleads.github.io

<!-- local-audit:2026-12-20:start -->

## 仓库说明与审计记录

### 用途

GitHub Pages / Jekyll 静态站点；当前首页基本是建站模板。

### 主要入口

- `index.md`、`_config.yml`。
- `index.md` 是首页，配置指定 `jekyll-theme-minimal`；未构建或发布。

### 已核对的范围

- 基准提交：`be62a7038b78`。配置/Notebook 文本解析 1 个文件。
- 执行的是只读静态检查，不是集成测试；未执行此仓库的脚本、联网下载或科研计算。

### 发现与限制

- 在上述覆盖范围内，未确认新的失败项；不等于代码可运行或算法正确。

### 建议的下一步

先把模板换成预期内容，保留首页路径，首次发布前用隔离的 Jekyll 环境检查模板和链接。

<!-- local-audit:2026-12-20:end -->
