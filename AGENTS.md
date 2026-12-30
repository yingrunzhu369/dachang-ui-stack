# AGENTS.md — 前端能力栈参考清单使用规则

本仓库是一份 **前端组件与动效选型参考清单**，不是可 `import` 的代码包，也不是页面模板。
AI Agent 进入本仓库或被引用来做前端实现时，按以下规则读取与执行。

## 1. 先读什么

1. `README.md`：四层能力模型、8 库矩阵、逐个拆解、三个组合配方
2. `PROMPT.md`：可直接复用的提示词
3. `SOURCE.md`：原推逐字存档、短链对照与核验记录（需要核对原始表述时再读）

## 2. 按需求选型，不按名字挑

| 需求 | 选用 | 现仓库 |
|---|---|---|
| 弹窗/下拉/标签页等无障碍交互骨架 | Radix Primitives | https://github.com/radix-ui/primitives |
| 状态切换、布局让位、滚动驱动动画 | Motion | https://github.com/motiondivision/motion |
| 开场序列、时间轴编排、交错动画 | Anime.js | https://github.com/juliangarnier/anime |
| Hero 光效、跑马灯、数字滚动等成品特效 | Magic UI | https://github.com/magicuidesign/magicui |
| 拖拽上传文件区 | react-dropzone | https://github.com/react-dropzone/react-dropzone |
| 图表 / 数据看板 | Apache ECharts | https://github.com/apache/echarts |
| ⌘K 全局命令面板 | cmdk | https://github.com/dip/cmdk |
| 暗色模式切换按钮 | react-toggle-dark-mode | https://github.com/JoseRFelix/react-toggle-dark-mode |

## 3. 最重要的原则：参考手法，不照搬风格

- 这 8 个库提供的是 **交互能力、动效手法与缓动节奏的参考**，不是视觉模板。
- 动手前必须先读取当前项目已有的设计系统：配色、字体、圆角、间距、阴影、品牌调性、组件规范。
- 只借鉴「怎么动、何时动、如何缓动」；颜色、材质、形状、密度一律沿用项目本身，禁止直接套用库的示例 Demo 外观（尤其 Magic UI 的霓虹暗色科技风）。
- 业务系统（管理后台、库存、表单类）应克制动效，不堆砌粒子/光晕类特效。
- 同一屏保持统一的时长与缓动曲线，尊重 `prefers-reduced-motion`。
- 需求若属于纯动效手法，可交叉参考另一份公开清单 `UIdongxiaoku`。

## 4. 落地步骤

1. 确认项目技术栈与包管理器：8 个中 6 个面向 React，Vue/原生项目需另选替代或只借思路。
2. 按需求选 1–2 个最合适的库，不要一次全装。
3. 注意分发形态：Magic UI 复制源码进项目；其余 `npm install`（ECharts 常配 `echarts-for-react`）。
4. 检查 API 版本：Anime.js 用 v4/v5 写法；cmdk 仓库现址为 `dip/cmdk`。
5. 接入后调时长、缓动与触发时机，使其在用户自己的视觉风格里自然协调。
6. 商用分发注意许可：ECharts 为 Apache-2.0（保留 LICENSE/NOTICE），其余 MIT。

## 出处

整理自 jackluos (@jackluos3lpo) 的公开推文 https://x.com/jackluos3lpo/status/2137803210048110672 ，著作权归原作者；各开源库遵循各自仓库 LICENSE。
