# love-landing

一个极简的单页落地页，托管在 GitHub Pages，自定义域名为 [love.cmd.page](https://love.cmd.page)。

页面会根据访问的域名（`location.hostname`）动态展示站点名和后缀，目前支持：

- `love.cmd.page` → love
- `yuanbao.loc.cc` / `zhulianghao.loc.cc` → 互为“另一入口”
- 其他域名 → 按第一个 `.` 拆分，自动取前缀和后缀展示

## 目录结构

```
.
├── CNAME       # GitHub Pages 自定义域名
├── index.html  # 单页站点（内联 CSS / JS，无外部依赖）
├── LICENSE
└── README.md
```

## 本地预览

直接双击打开 `index.html` 即可，或在项目目录启动一个静态服务器：

```bash
python3 -m http.server 8000
```

然后访问 <http://localhost:8000>。如需预览某个域名对应的效果，可以临时修改 `index.html` 中 `sites` 对象或通过本地 hosts 映射测试。

## 部署

仓库已启用 GitHub Pages，推送到 `main` 分支后自动发布：

1. `CNAME` 文件指定自定义域名 `love.cmd.page`
2. 在域名服务商处将 `love.cmd.page` 的 DNS 解析到 GitHub Pages（CNAME 记录指向 `zhulianghao.github.io`）
3. 在仓库 **Settings → Pages** 中确认 Source 为 `main` 分支根目录

## 许可证

[MIT](LICENSE)
