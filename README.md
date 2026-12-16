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
├── index.html  # 极简首页（域名信息 / 导航入口）
├── home.html   # 个人主页（单文件，内联 CSS / JS，无外部依赖）
├── LICENSE
└── README.md
```

## 个人主页（home.html）

- 访问路径：`/home.html`；`zhulianghao.loc.cc` 会自动跳转到该页面，`love.cmd.page`、`yuanbao.loc.cc` 仍显示极简首页。
- 风格：ScreenBench `editorial`（暖黑纸面 `#14120f` + 象牙白 `#efe8dc` + 香槟金 `#d9b98c`）结合 Scrolltide 的滚动叙事（首屏字标滚动变换、经历时间线随滚动自绘）。
- 版块：Hero → 关于 → 项目 → 经历 → 联系页脚。
- **修改个人信息**：只需编辑 `home.html` 底部 `<script>` 里的 `SITE_DATA` 对象（姓名、简介、标签、数据、项目、经历、联系方式），页面其余部分都由它渲染。
- 已适配移动端，支持 `prefers-reduced-motion` 降级。

### 替换真实资料清单

- `SITE_DATA.name` / `SITE_DATA.monogram`：显示名与头像字母
- `SITE_DATA.hero`：首屏标题与简介
- `SITE_DATA.about`：关于段落、标签、数字统计
- `SITE_DATA.work.projects`：示例项目（标题、描述、标签、链接，默认指向 GitHub 主页）
- `SITE_DATA.journey.items`：经历时间线
- `SITE_DATA.contact`：邮箱占位 `hi@love.cmd.page` 等联系方式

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
