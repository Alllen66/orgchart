# Robotaxi Org Chart Site

这是一个可直接部署到 GitHub Pages 的纯静态站点。

当前结构：

- `index.html`：站点首页，统一展示和跳转各家公司组织架构页面
- `pony_org_map.html`：Pony.ai Robotaxi 业务组招聘组织画像
- `waymo-org-chart_2.html`：Waymo 非技术类部门架构图
- `didi_org_chart_v2.0.html`：滴滴网约车平台组织架构

## 部署到 GitHub Pages

1. 在 GitHub 新建一个仓库。
2. 把当前目录内容推送到仓库根目录。
3. 进入仓库 `Settings` -> `Pages`。
4. 在 `Build and deployment` 里选择 `Deploy from a branch`。
5. Branch 选择 `main`（或你的默认分支），目录选择 `/ (root)`。
6. 保存后等待 GitHub Pages 发布完成，首页会自动使用 `index.html`。

## 后续新增公司页面

1. 新增一个独立 HTML 文件，比如 `zoox_org_chart.html`。
2. 打开 `index.html`，在脚本里的 `pages` 数组增加一项：
   - `company`
   - `title`
   - `file`
   - `method`
   - `region`
   - `status`
   - `tracks`
   - `roles`
   - `keywords`
   - `desc`
   - `accent`
3. 提交并推送后，首页会自动把新页面展示出来。

## 建议

- 文件名尽量保持英文、短横线风格，便于后续长期维护。
- 如果未来页面数量明显增多，可以继续拆出 `assets/` 目录统一放样式、图片和脚本。
