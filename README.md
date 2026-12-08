# life-puzzle-site

这是「生活拼图」游戏用于 GitHub Pages 部署的静态站点目录。

## 目录说明

本目录内容由源码仓库 `life-puzzle` 的 `dist/` 构建产物复制而来，不存放源码。首次构建配置已在 `vite.config.ts` 中设置 `base: "./"`，因此所有资源都用相对路径引用，可以直接放在 GitHub Pages 的子路径下（例如 `https://k-9202.github.io/life-puzzle-site/`）。

- `index.html`：游戏入口
- `assets/`：JS / CSS 打包文件
- `images/`、`audio/`、`video/`：游戏素材
- `.nojekyll`：告诉 GitHub Pages 不要经过 Jekyll 处理，保留所有原始文件

## 发布到 GitHub Pages

1. 在 GitHub 新建一个**公开**仓库，建议名称：`life-puzzle-site`（不要勾选初始化 README / .gitignore）。
2. 在本目录执行（把 `<仓库地址>` 换成第 1 步得到的 HTTPS 地址）：

   ```bash
   git init
   git add -A
   git commit -m "deploy: life puzzle static site"
   git branch -M main
   git remote add origin <仓库地址>
   git push -u origin main
   ```

3. 进入 GitHub 仓库 → Settings → Pages → Build and deployment：
   - Source：Deploy from a branch
   - Branch：选 `main`，目录选 `/ (root)`
   - 保存后等待几分钟，访问 `https://<用户名>.github.io/life-puzzle-site/`。

## 以后源码更新后怎么同步

在源码仓库 `life-puzzle` 里重新构建：

```bash
npm run build
```

然后把新生成的 `dist/` 内容覆盖到本目录（保留 `.nojekyll` 和本 README），再提交推送：

```bash
git add -A
git commit -m "deploy: update game build"
git push
```
