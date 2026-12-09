# Christmas Tree · v17.6

纯前端单文件圣诞树页面：Canvas 粒子 3D 旋转圣诞树 + 顶部星辰 + 飘雪 + 点击涟漪加速。

## 预览

直接用浏览器打开 `index.html`（无需构建、无任何外部依赖）。

## 部署到 GitHub Pages

1. 新建仓库，例如 `christmas-tree-v17.6`，可见性选择 Public。
2. 把 `index.html` 上传到仓库根目录（Add file → Upload files）。
3. 进入 Settings → Pages，Source 选择 `Deploy from a branch`，Branch 选 `main` / `(root)`，保存。
4. 1~2 分钟后访问：`https://<你的用户名>.github.io/christmas-tree-v17.6/`

## 本地 git 方式

```bash
git init
git add index.html README.md .nojekyll
git commit -m "feat: christmas tree v17.6"
git branch -M main
git remote add origin https://github.com/<你的用户名>/christmas-tree-v17.6.git
git push -u origin main
```

## 交互

- 点击/触摸画面：旋转加速 2.6 秒，并产生一圈金色涟漪
- 自适应窗口尺寸与高分屏（devicePixelRatio 上限 2）