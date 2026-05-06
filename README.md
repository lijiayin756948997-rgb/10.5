# 周工时计算器（静态页）

单文件 `index.html`，可部署到任意静态托管，得到 **https 链接** 分享给同事使用。

## 方式一：GitHub Pages（推荐，免费）

1. 在 [GitHub](https://github.com/new) 新建空仓库（例如 `worktime-calc`）。
2. 在本目录执行（把地址换成你的仓库）：

```bash
git init
git add index.html .github .gitignore README.md
git commit -m "Add work hour calculator"
git branch -M main
git remote add origin git@github.com:你的用户名/worktime-calc.git
git push -u origin main
```

3. 打开仓库 **Settings → Pages**，**Build and deployment** 里 **Source** 选 **GitHub Actions**。
4. 等待 **Actions** 里 “Deploy to GitHub Pages” 跑绿，再回到 Pages 页面查看网址，一般为：  
   `https://你的用户名.github.io/worktime-calc/`

## 方式二：Netlify Drop（最快，不用命令行）

打开 [Netlify Drop](https://app.netlify.com/drop)，把本文件夹里的 **`index.html`** 拖进去，会得到随机子域名链接（可在后台改成短名）。

## 方式三：Vercel

把仓库导入 [Vercel](https://vercel.com)，**Root Directory** 选仓库根目录（含 `index.html`），部署后使用分配的 `*.vercel.app` 域名即可。

---

数据仅在浏览器本地填写，不会上传到服务器。
