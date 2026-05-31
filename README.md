# GitHub Pages 发布说明

本目录已经整理成可直接用于 GitHub Pages 的静态网站仓库内容，包含桌面版与手机版两个正式页面。

## 目录说明

- `index.html`
  发布入口页。根据屏幕宽度自动分流，并保留桌面版、手机版两个明确链接。
- `desktop.html`
  桌面版正式报告页。
- `mobile.html`
  手机版正式报告页。
- `404.html`
  回退页，统一返回入口页。
- `.nojekyll`
  关闭 Jekyll 处理，避免静态文件被额外改写。
## 发布后链接

- 入口页：`https://你的域名/`
- 桌面版：`https://你的域名/desktop.html`
- 手机版：`https://你的域名/mobile.html`

## 使用步骤

1. 在 GitHub 新建一个公开仓库。
2. 将本目录中的全部文件和文件夹上传到仓库根目录。
3. 第一次上传后，进入仓库的 `Settings -> Pages`。
4. 在 `Build and deployment` 中把 `Source` 设为 `Deploy from a branch`。
5. 将 `Branch` 设为 `main`，目录设为 `/(root)`。
6. 保存后等待 GitHub Pages 完成发布。
7. 发布成功后，GitHub 会给出一个 `https://...github.io/.../` 的地址。

## 备注

- 如果仓库名是 `你的用户名.github.io`，发布地址通常是根域名。
- 如果仓库名是普通项目名，发布地址通常会带项目路径。
- 当前页面是纯静态单文件页面，不依赖后端服务。
- 如需免手动点选，也可使用同目录外的 PowerShell 发布脚本通过 GitHub API 自动创建仓库、上传文件并启用 Pages。
