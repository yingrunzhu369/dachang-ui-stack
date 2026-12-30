# SOURCE.md — 原始推文存档与核验记录

## 1. 来源信息

- 作者：jackluos (@jackluos3lpo)，认证账号，23,258 followers
- 推文：https://x.com/jackluos3lpo/status/2137803210048110672
- 发布时间：2026-12-29 06:49:38 UTC（北京时间 2026-12-29 14:49）
- 互动：1,502 likes / 164 retweets / 2,454 bookmarks / 153,747 views
- 附带媒体：24 秒演示视频，1920x1080
  `https://video.twimg.com/amplify_video/2137800729465401344/vid/avc1/1920x1080/RQRBNmUCc0FcxPph.mp4?tag=29`
  缩略图 `https://pbs.twimg.com/amplify_video_thumb/2137800729465401344/img/2wc2TBBdMy2hkUzi.jpg`
- 抓取方式：X 正文直抓受限，经 `api.fxtwitter.com` 与 `api.vxtwitter.com` 镜像取回原文与媒体元数据。

## 2. 推文正文（逐字存档）

```
原来大厂官网的高级感，真的可以直接下载。

8 个顶级前端仓库，全部免费开源：

1. 高级 UI 动效：http://github.com/magicuidesign/magicui
2. 企业级交互组件：http://github.com/radix-ui/primitives
3. 专业动画引擎：http://github.com/motiondivision/motion
4. 文件拖拽交互：http://github.com/react-dropzone/react-dropzone
5. 数据可视化：http://github.com/apache/echarts
6. 创意动画引擎：http://github.com/juliangarnier/anime
7. 全局命令面板：http://github.com/pacocoursey/cmdk
8. 动态主题切换：http://github.com/JoseRFelix/react-toggle-dark-mode
```

（原文为 t.co 短链，上表已替换为 fxtwitter 解析出的目标地址。）

## 3. 短链 → 目标地址对照

| # | t.co 短链 | 解析结果 |
|---|---|---|
| 1 | https://t.co/mtnFvy5My4 | http://github.com/magicuidesign/magicui |
| 2 | https://t.co/PXocf2PamF | http://github.com/radix-ui/primitives |
| 3 | https://t.co/4DD0G2WKKR | http://github.com/motiondivision/motion |
| 4 | https://t.co/9n4csQB7tO | http://github.com/react-dropzone/react-dropzone |
| 5 | https://t.co/Nv9kmftshe | http://github.com/apache/echarts |
| 6 | https://t.co/UIg1voZElT | http://github.com/juliangarnier/anime |
| 7 | https://t.co/x2YNyjgUo3 | http://github.com/pacocoursey/cmdk |
| 8 | https://t.co/FHEAlus2qv | http://github.com/JoseRFelix/react-toggle-dark-mode |

## 4. 仓库核验（2026-12-30，GitHub REST API + npm registry）

| # | 仓库 | 状态 | Star | 语言 | 许可 | 最新 push | npm 最新版 |
|---|---|---|---|---|---|---|---|
| 1 | magicuidesign/magicui | 有效 | 24,863 | MDX | MIT | 2026-12-30 | 复制粘贴分发，无 npm 包 |
| 2 | radix-ui/primitives | 有效 | 19,968 | TypeScript | MIT | 2026-12-28 | @radix-ui/react-dialog 1.3.8 |
| 3 | motiondivision/motion | 有效 | 37,814 | TypeScript | MIT | 2026-12-29 | motion 15.0.3 |
| 4 | react-dropzone/react-dropzone | 有效 | 11,190 | TypeScript | MIT | 2026-12-28 | react-dropzone 20.2.3 |
| 5 | apache/echarts | 有效 | 68,140 | TypeScript | Apache-2.0 | 2026-12-29 | echarts 6.1.0 |
| 6 | juliangarnier/anime | 有效 | 76,732 | JavaScript | MIT | 2026-12-16 | animejs 5.1.0 |
| 7 | pacocoursey/cmdk → **dip/cmdk** | 301 迁移 | 13,599 | TypeScript | MIT | 2025-10-29 | cmdk 1.1.1 |
| 8 | JoseRFelix/react-toggle-dark-mode | 有效 | 216 | TypeScript | MIT | 2026-04-10 | react-toggle-dark-mode 2.0.0 |

## 5. 对原推的修正与补充

1. **第 7 项仓库已迁移**：`https://github.com/pacocoursey/cmdk` 现 301 到 `https://github.com/dip/cmdk`；API 侧为 `repositories/514395914`。README 使用现地址。
2. **第 1 项不是 npm 包**：Magic UI 采用 shadcn 式复制源码分发，不能 `npm install magicui`。
3. **第 6 项 API 已换代**：Anime.js v4 起 API 重写，v3 时代 `anime.timeline()` 教程已失效，当前 v5.1.0。
4. **第 5 项许可不同**：Apache ECharts 为 Apache-2.0，其余 7 个均为 MIT。
5. **第 8 项维护低频**：216 star、2026-04 后无更新，仅作清单忠实还原，工程上建议自行实现主题切换动画。
6. **技术栈偏向**：8 个中 6 个面向 React，原推未说明，实际选型需注意。
