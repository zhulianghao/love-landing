# love-landing

个人主页站点，托管在 GitHub Pages，自定义域名为 [love.cmd.page](https://love.cmd.page)。

- `https://love.cmd.page/` / `https://zhulianghao.loc.cc/` → 直接展示个人主页
- `https://yuanbao.loc.cc/` / `https://loc.cc/` → 自动跳转到 `/landing.html`，展示原极简域名页

## 目录结构

```
.
├── CNAME         # GitHub Pages 自定义域名
├── index.html    # 个人主页（根路径默认页面，单文件，内联 CSS / JS，无外部依赖）
├── landing.html  # 原极简域名页（供 yuanbao.loc.cc / loc.cc 使用）
├── LICENSE
└── README.md
```

## 个人主页（index.html）

- 访问路径：根路径 `/` 直接展示个人主页，无需 `/home` 等子路径；在 `index.html` 中根据域名把 `yuanbao.loc.cc`、`loc.cc` 转到 `/landing.html`。
- 风格：暗色极光 + 液态玻璃 —— 参考 ScreenBench `aurora / optics / paper / waylight` 的磨砂玻璃层次与玻璃 dock，结合 Scrolltide `drop-a-line / fluxora / glacier` 的光影与悬浮玻璃导航。背景为原生 WebGL2 极光流光（随鼠标与滚动变化），导航、内容面板、项目卡片、经历时间线均为 `backdrop-filter` 玻璃材质，点击项目卡片会弹出磨砂玻璃模态详情层。
- 版块：Hero（玻璃球 + 渐变流光字标）→ 关于 → 项目（可点击打开玻璃模态）→ 经历（渐变光轨自绘）→ 联系页脚。
- **修改个人信息**：只需编辑 `index.html` 底部 `<script>` 里的 `SITE_DATA` 对象（姓名、简介、标签、数据、项目、经历、联系方式），页面其余部分都由它渲染。
- 已适配移动端；支持 `prefers-reduced-motion` 降级（静态背景、关闭动效）；WebGL2 不可用时自动回退到 CSS 极光渐变背景。

### 替换真实资料清单

- `SITE_DATA.name` / `SITE_DATA.monogram`：显示名与头像字母
- `SITE_DATA.hero`：首屏标题与简介
- `SITE_DATA.about`：关于段落、标签、数字统计
- `SITE_DATA.work.projects`：示例项目（标题、分类、描述、玻璃模态中的 `detail` 长描述与 `points` 要点、标签、链接，默认指向 GitHub 主页）
- `SITE_DATA.journey.items`：经历时间线
- `SITE_DATA.contact`：邮箱占位 `hi@love.cmd.page` 等联系方式

## 本地预览

直接双击打开 `index.html` 即可，或在项目目录启动一个静态服务器：

```bash
python3 -m http.server 8000
```

然后访问 <http://localhost:8000/> 查看个人主页，<http://localhost:8000/landing.html> 查看原极简页。如需预览某个域名对应的效果，可通过本地 hosts 映射测试。

## 部署

仓库已启用 GitHub Pages，推送到 `main` 分支后自动发布：

1. `CNAME` 文件指定自定义域名 `love.cmd.page`
2. 在域名服务商处将 `love.cmd.page` 的 DNS 解析到 GitHub Pages（CNAME 记录指向 `zhulianghao.github.io`）
3. 在仓库 **Settings → Pages** 中确认 Source 为 `main` 分支根目录

## 许可证

[MIT](LICENSE)
