# quanhauangfrigirhing

gamer-quanhuang-phone-pc — 像素拳皇（手机 / 电脑可玩）单文件版。

## 在线试玩

- 我的学习网站：https://smile-everyday.pages.dev/games/pixel-kof/
- 本项目仓库：https://github.com/smilejoker12/quanhauangfrigirhing

## 怎么玩

直接打开 `index.html` 即可游玩，手机和电脑通用。游戏里有 5 种模式：人机对战、双人对战、五关挑战、无尽生存和自由练习。支持手机按键 / 摇杆两种操作，也支持手动切换横屏。

## 技术栈

- **原生 HTML5 + CSS3 + JavaScript（ES6+）**，没有使用框架、构建工具或第三方依赖
- **Canvas 2D** 绘制像素舞台、角色、技能特效和界面装饰
- **Pointer Events** 处理鼠标与触屏输入（按钮 + 虚拟摇杆）；按键按下时捕获指针，避免手指滑出后误触相邻按键
- **Web Audio API** 在浏览器里合成音效，不加载外部音频文件
- **`localStorage`** 保存战绩、控制方式、横竖屏偏好等设置
- **`requestAnimationFrame`** 驱动主循环，固定 1/60 秒逻辑步进更新战斗状态
- **调试/测试**：带 `?debug` 参数会挂出 `window.__KOF_DEBUG`，可配合 Edge 无头模式 + Playwright 做交互、布局和 AI 对局模拟

## 实现形式

- **单文件交付**：CSS、HTML、JavaScript 全部写在一个 `index.html` 里（约 3300 行 / 172 KB），浏览器双击打开就能运行
- **页面结构**：标题页、选人页、对战页三个界面，通过 `hidden` 和 `body[data-screen]` 切换
- **核心内容**：16 个角色、5 种模式、三档 AI 难度、回合与胜负状态机
- **横屏实现**：竖屏战斗中点击「横屏」会把战斗界面整体旋转 90°，用 CSS 重新排列舞台和两侧操作区；2P 布局、结算面板也有单独适配
- **运行环境**：只需要现代浏览器；放到网站静态目录后由静态路由提供，不需要单独的后端服务或数据库

## 协作与贡献

这个项目前后改了四版：

- 第三版：由朋友 `djjd7512-debug` 优化人物形象，补充新角色和游戏模式
- 第四版：由我整合前几版内容，测试选人、开局、战斗、退出、重开和结算流程，并完成手机横屏最终版

## 贡献者

- [smilejoker12](https://github.com/smilejoker12) — 作者，整合、测试、横屏最终版
- [djjd7512-debug](https://github.com/djjd7512-debug) — 贡献者，人物形象优化、角色与模式扩展

## 说明

本项目为个人学习练习，角色和名称致敬 SNK《拳皇》，仅作同人练习，不用于商业用途。
