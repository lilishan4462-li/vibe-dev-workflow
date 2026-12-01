# AI 友好开源 UI / 图标 / 动效 / 配色 / 灵感资源弹药库

> 本资源库供 **Phase 02（产品 UI 与视觉规范）** 调用。所有站点均具备**在线可视化预览**且支持 **CLI / `npx shadcn add` / npm / 单文件源码直贴 / 自带 `SKILL.md`**，确保小白能直观“看图挑风格”，AI 能精准落地不走样。
>
> **🔗 推荐前先确认链接可用**：下表整理于 2026-11，开源项目会改名、迁移或停更（尤其是 Animal Island UI、Inkra 这类个人维护的小众项目）。宿主能联网时，给用户推荐前先打开链接确认仍可访问、项目仍在维护；打不开就换同类替代，并告诉用户换了哪个。不能联网时，在推荐里注明“链接未实时核验”。
>
> **💡 无 Node / 纯原生 HTML 项目降级法则**：若 Phase 01 选定了免构建的纯原生 HTML/CSS/JS（双击 `file://` 直接打开），**切勿强行运行 `npm install` 或依赖不稳定外部 CDN**！应将用户选中的开源组件库视觉语言精准提取为 `DESIGN.md` 的 CSS 变量与组件规则，并将对应开源图标库（如 Lucide / Phosphor）整理为统一风格的**离线内联 SVG 图标集**，确保零依赖双击打开 100% 还原质感。

---

## 一、通用与 SaaS 骨架组件库（最稳、最常用）

| 名称 | 预览官网 / 仓库 | 视觉风格与特点 | AI 调用方式 | 适用项目 |
|---|---|---|---|---|
| **shadcn/ui** | https://ui.shadcn.com/ | 现代极简、高度可控、全网 AI 模型最熟悉的 React + Tailwind 源码级组件体系 | `npx shadcn@latest init` & `add <component>` | SaaS、管理后台、AI 应用、工具站首选 |
| **HeroUI**（原 NextUI） | https://heroui.com/ | 精致清爽的现代 SaaS 风格，内置丝滑动效、暗黑模式与 React Aria 无障碍 | `npm i @heroui/react framer-motion` | 商业级 Web App、现代 SaaS 产品 |
| **Origin UI** | https://originui.com/ | 基于 Tailwind + Radix 的高密度实用组件块（输入框、表格、导航、开关等细节极佳） | 复制源码或 `npx shadcn` registry 引入 | 表单密集型后台、效率工具、仪表盘 |
| **21st.dev** | https://21st.dev/ | **开源组件超级市场**：聚合全网数千个 React + Tailwind 现成区块（Hero、定价页、登录、卡片、侧边栏） | 一键复制 / `npx shadcn` CLI / 官方 MCP | 想快速拼装高颜值落地页与完整区块 |

---

## 二、高辨识度个性化风格组件库（告别千篇一律）

| 名称 | 预览官网 / 仓库 | 视觉风格与特点 | AI 调用方式 | 适用项目 |
|---|---|---|---|---|
| **Animal Island UI** | https://github.com/guokaigdg/animal-island-ui | 动森可爱风：暖色圆润胶囊卡片、3D 立体按键、自带 `naive-icons`；**仓库内置 `SKILL.md` 与 `PROMPT.md`**（另有 Vue 版 `animal-island-vue`） | `npm` 安装或直接读取仓库 `SKILL.md` | 趣味打卡、宠物/生活社区、可爱风格个人站 |
| **Inkra** | https://inkrajs.github.io/ | 铅笔手绘风：手写字体、纸张纹理、自然抖动线条、支持日历与地图组件 | `@inkra/react` npm 安装 | 个人博客、手账工具、创意作品集、教育应用 |
| **Wired Elements** | https://wiredjs.com/ | 基于 `rough.js` 的手绘草图风 Web Components（跨框架可用，React/Vue/纯 HTML 通吃） | `npm i wired-elements` | 极简草图风应用、轻量创意工具、互动原型 |
| **Retro / Brutalism 风格参考** | 基于 Tailwind + `shadcn/ui` 定制（搭配 [tweakcn.com](https://tweakcn.com/) Neo-Brutalism 预设） | 新野兽派（粗黑边框、硬投影、高饱和撞色）或 ASCII 复古终端风（纯黑底 + 等宽字体） | 写入 `DESIGN.md` CSS Token 即可全局生效 | 极客工具、独立开发者作品集、AI 实验站 |

---

## 三、动效与高级微交互组件库（给网页注入“呼吸感”）

| 名称 | 预览官网 | 招牌效果 | AI 调用方式 | 使用提醒 |
|---|---|---|---|---|
| **React Bits** | https://reactbits.dev/ | 光标网格、悬停反光、文字入场动效、点击火花、WebGL/Canvas 背景，零强制包体积负担 | `npx shadcn` / `jsrepo` CLI 或单文件复制 | 挑 1~2 个点睛交互即可，切忌堆满全屏 |
| **Magic UI** | https://magicui.design/ | 专为落地页打造的流光边框、Marquee 滚动墙、Bento 网格、数字跳动、粒子特效 | `npx shadcn@latest add @magicui/<name>` | 非常适合 SaaS 官网首屏与功能亮点展示 |
| **Aceternity UI** | https://ui.aceternity.com/ | 3D 视差卡片、聚光灯 Hero、时间轴、流光背景等强视觉冲击组件 | 复制组件源码（基于 Tailwind + Motion） | 适合创意展示站、AI 产品发布页 |
| **Kokonut UI** | https://kokonutui.com/ | 细腻的微交互组件（变形确认按钮 Confirm Morph、AI 对话框、丝滑弹窗） | `npx shadcn@latest add @kokonutui/<name>` | 提升按钮点击、确认、表单提交的手感 |

---

## 四、统一图标库 & 一键配色器（根治 AI 味必备）

| 类别 | 名称 | 预览官网 | 特点与规范用法 |
|---|---|---|---|
| **图标库（首选）** | **Lucide Icons** | https://lucide.dev/ | 线条干净统一、与 shadcn/ui 天生绝配（`npm i lucide-react`），**严禁再让 AI 乱插 Emoji 替代功能图标** |
| **图标库（多字重）** | **Phosphor Icons** | https://phosphoricons.com/ | 提供 Thin / Light / Regular / Bold / Fill / Duotone 6 种风格，适配从极简到温暖双色 |
| **图标库（全网聚合）** | **Iconify** | https://iconify.design/ | 聚合 20 万+ 开源图标（含 Tabler、Heroicons、Solar、Mochi/可爱风格等），一站找齐 |
| **可视化调色器** | **tweakcn** | https://tweakcn.com/ | 可视化实时预览并微调 `shadcn/ui` 配色、字体、圆角与阴影，**一键导出 CSS 变量写入 `DESIGN.md`** |

---

## 五、顶级审美与布局灵感参考站（不限于代码，帮小白打开眼界）

- **Godly**（https://godly.website/）：精选全球顶级创意网页与动效灵感，按风格/类型筛选。
- **Mobbin**（https://mobbin.com/）：海量真实大厂 Web & App 完整用户流程截图，做 SaaS/工具布局抄作业神器。
- **Awwwards**（https://www.awwwards.com/）：年度网页设计大奖，学习大胆的「许愿式」布局、排版与交互节奏。
- **非网页灵感来源**（丁丁特别强调）：画作、动画片、主机/独立游戏 UI（如动森、女神异闻录）、电影海报、短视频平台收藏的美术风格词条（如孟菲斯、波普、剪纸、孔版印刷 Risograph、复古未来主义）都可以直接截图或描述给 AI 作为视觉参考！

---

## 六、Phase 02「小白选品导购」快捷推荐配方表

当用户不知道选哪套时，直接根据其 Phase 01 产品定位从下表选出 **3 套最匹配的方案**，附上官网链接供其点开挑选：

| 产品定位 | 推荐配方 A（稳妥商业风） | 推荐配方 B（高质感创意风） | 推荐配方 C（个性破圈风） |
|---|---|---|---|
| **SaaS / 效率工具 / 后台系统** | `shadcn/ui` + `Lucide` + `tweakcn` 克制色板 | `HeroUI` + `Phosphor Duotone` + `Kokonut UI` 微交互 | `Origin UI` + `Lucide` + Neo-Brutalism 亮色强调 |
| **AI 工具 / 产品官网 / 落地页** | `shadcn/ui` + `Magic UI` + `Lucide` | `21st.dev` 精选区块 + `React Bits` 动效 + `Phosphor` | `Aceternity UI` 暗黑聚光灯 + 等宽字体终端风 |
| **个人主页 / 作品集 / 博客** | 极简排版（宋体/黑体混排）+ `Lucide` + `React Bits` | `Inkra` 铅笔手绘风 + 手写体 + 纸张纹理 | ASCII 复古字符风 / 许愿式互动主页（自创小彩蛋） |
| **打卡 / 社区 / 轻生活应用** | `HeroUI` 暖色调 + `Phosphor Fill` + 轻音效/微动效 | `Animal Island UI` 动森风 + `naive-icons` | 卡片翻转 + `Kokonut UI` 变形按钮 + 柔和插画风 |
