# love-landing

「爱」主题光影展示站点，托管在 GitHub Pages，自定义域名为 [love.cmd.page](https://love.cmd.page)。

- `https://love.cmd.page/` → 直接打开「爱」主题光影首页
- `https://yuanbao.loc.cc/` / `https://loc.cc/` → 如需访问旧极简域名页，可打开 `/landing.html`

## 目录结构

```
.
├── CNAME                 # GitHub Pages 自定义域名
├── index.html            # 「爱」主题光影首页（根路径默认页面，单文件，内联 CSS / JS，无外部依赖）
├── landing.html          # 原极简域名页
├── love-website-design.md # 设计文档
├── LICENSE
└── README.md
```

## 「爱」主题首页（index.html）

按 [love-website-design.md](love-website-design.md) 制作：一个只做展示的静态单页，以「柔和的暖白光洒进房间」为意象，用滚动镜头串联五个空间。

- **滚动叙事**：窗边的光 → 桌面上的光影 → 房间深处的光 → 被光完全包围 → 慢慢散开结束。每个空间配有简短的中文诗句，随滚动轻柔出现、淡出。
- **光影图案**：三叶草、戒指、风车、牵手、拥抱、接吻由暖光与阴影渐渐显形，每个空间 1–2 个，不直接硬描。
- **光影与材质**：原生 WebGL2 全屏着色器实时绘制窗边光束、桌面光斑、深处光廊、四周包围的暖光与散开的余韵；叠加薄纱 / 玻璃质感的柔光层与浮尘颗粒。整页以干净的暖白为底，用柔和的暖灰阴影托出暖白高光，三叶草等图案以浅蜜色 / 琥珀金显形，避免过曝的塑料渐变。
- **交互**：
  - 滚动：分层视差与光线推移，像移动的电影镜头；
  - 鼠标：光线随指针轻轻偏移，不绑定其他鼠标事件；
  - 风声：极轻的远处风声环境音（Web Audio 程序合成，无音频文件），右上角按钮可随时开关。浏览器禁止自动播放时，会在首次点击 / 按键 / 触摸时尝试开启，也可直接点击按钮。
- **结尾**：光慢慢包围画面，最后一句轻轻浮现再淡出，留下安静的暖白。
- **降级与适配**：适配手机与桌面；支持 `prefers-reduced-motion`（关闭动画、光斑跟随与模糊位移，保留滚动叙事）；WebGL2 不可用时回退到 CSS 暖光渐变背景。
- **修改文案 / 图案**：文案直接写在 `index.html` 的 `<main class="story">` 中；图案在 `.stage` 内的 `.motif` SVG 里，出现区间在脚本的 `MOTIF_CONFIG` 中调整。

## 本地预览

直接双击打开 `index.html` 即可，或在项目目录启动一个静态服务器：

```bash
python3 -m http.server 8000
```

然后访问 <http://localhost:8000/> 查看「爱」主题首页，<http://localhost:8000/landing.html> 查看原极简页。

## 部署

仓库已启用 GitHub Pages，推送到 `main` 分支后自动发布：

1. `CNAME` 文件指定自定义域名 `love.cmd.page`
2. 在域名服务商处将 `love.cmd.page` 的 DNS 解析到 GitHub Pages（CNAME 记录指向 `zhulianghao.github.io`）
3. 在仓库 **Settings → Pages** 中确认 Source 为 `main` 分支根目录

## 许可证

[MIT](LICENSE)
