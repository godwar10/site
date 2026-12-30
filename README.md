# 应用隐私政策

[应用目录](https://godwar10.github.io/site/)

网站由 GitHub Pages 从 `main` 分支根目录发布。全部页面均为静态 HTML，无需构建。应用商店应使用对应应用的政策直达链接。

## 目录结构

采用**项目优先**的目录结构，每个应用的所有页面放在一个目录下：

```
<app>/
  privacy/index.html  -> https://godwar10.github.io/site/<app>/privacy/
  support/index.html  -> https://godwar10.github.io/site/<app>/support/
  terms/index.html    -> https://godwar10.github.io/site/<app>/terms/
```

### 现有应用

| 应用 | 目录 | 链接 |
|------|------|------|
| 高高识字 | `gaogaoshizi/` | [隐私政策](https://godwar10.github.io/site/gaogaoshizi/privacy/) · [技术支持](https://godwar10.github.io/site/gaogaoshizi/support/) |
| 一键隐私打码 | `privacy-blur/` | [隐私政策](https://godwar10.github.io/site/privacy-blur/privacy/) |
| 素拍证件照 | `shotid/` | [隐私政策](https://godwar10.github.io/site/shotid/privacy/) · [技术支持](https://godwar10.github.io/site/shotid/support/) · [用户协议](https://godwar10.github.io/site/shotid/terms/) |

## 添加应用

1. 创建 `<app-id>/privacy/index.html`，其中 `<app-id>` 使用稳定的英文标识符。如需技术支持和使用条款页面，同样在 `<app-id>/` 下创建 `support/` 和 `terms/` 目录。
2. 复用 `assets/style.css`，把应用图标放在 `assets/`。逐项核对新应用的实际权限、数据用途、第三方服务、保留和删除方式、联系方式及生效日期。各应用独立维护政策正文。
3. 在根目录 `index.html` 的应用列表里添加链接，使用相对路径。只提交可以公开的文件。
4. 在仓库根目录执行 `python3 -m http.server 8000 --bind 127.0.0.1`，打开 [本地目录](http://127.0.0.1:8000/) 检查手机和桌面布局、应用直达链接和返回导航。推送后验证线上地址。

## 兼容旧链接

高高识字的旧链接 `privacy/gaogaoshizi/` 和 `support/gaogaoshizi/` 保留重定向页面，自动跳转到新位置。
