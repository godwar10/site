# 应用隐私政策

[应用目录](https://godwar10.github.io/site/)

## 高高识字

- [高高识字隐私政策](https://godwar10.github.io/site/privacy/gaogaoshizi/)
- [高高识字技术支持](https://godwar10.github.io/site/support/gaogaoshizi/)

## 一键隐私打码

- [一键隐私打码隐私政策](https://godwar10.github.io/site/privacy/privacy-blur/)

## 素拍证件照

- [素拍证件照隐私政策](https://godwar10.github.io/site/privacy/shotid/)
- [素拍证件照用户协议](https://godwar10.github.io/site/terms/shotid/)
- [素拍证件照技术支持](https://godwar10.github.io/site/support/shotid/)

---

网站由 GitHub Pages 从 `main` 分支根目录发布。全部页面均为静态 HTML，无需构建。应用商店应使用对应应用的政策直达链接。

## 添加应用

1. 在 `privacy/` 下创建一个稳定的英文目录名，例如 `privacy/my-app/`，在其中添加 `index.html`。发布后保留路径，避免旧链接失效。
2. 复用 `assets/style.css`，把应用图标放在 `assets/`。逐项核对新应用的实际权限、数据用途、第三方服务、保留和删除方式、联系方式及生效日期。各应用独立维护政策正文。
3. 在根目录 `index.html` 的应用列表里添加链接，使用相对路径。只提交可以公开的文件。
4. 在仓库根目录执行 `python3 -m http.server 8000 --bind 127.0.0.1`，打开 [本地目录](http://127.0.0.1:8000/) 检查手机和桌面布局、应用直达链接和返回导航。推送后验证线上地址。
