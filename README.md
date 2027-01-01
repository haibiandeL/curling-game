# 🥌 冰壶大作战 Curling Clash

![make.fun](https://make.fun/badge/best-curling-game-20261228-2125.svg)
![rank](https://make.fun/badge/best-curling-game-20261228-2125/haibiandeL/curling-game/rank.svg)
![reward](https://make.fun/badge/best-curling-game-20261228-2125/haibiandeL/curling-game/reward.svg)

Bounty: [Make the best curling game](https://make.fun/bounty/best-curling-game-20261228-2125)


一款单文件网页冰壶游戏，为 make.fun 赏金任务 **"Make the best curling game"** 而作。
纯 Canvas + 原生 JavaScript，零外部依赖，双击 `index.html` 即可游玩，手机浏览器同样适配。

## 玩法

- **投壶**：按住红壶往下拉（弹弓式瞄准），虚线显示预测轨迹与落点，松手投出。
  拉得越长劲越大；左右偏移会让壶带旋转，滑行末段走弧线（curl）。
- **擦冰**：壶滑行时按住「🧹 擦冰!」按钮，或在壶前方快速搓屏幕，
  可减小冰面摩擦，让壶滑得更远、弧线更直——时机和力度都要拿捏。
- **碰撞**：壶与壶之间是真实的弹性碰撞物理，可以击打对手占位的壶、
  借力走位、做掩护。撞击有冰屑粒子、震屏和合成音效。
- **规则**：
  - 每局双方各投 4 壶，轮流投掷，先手逐局轮换；
  - 壶必须越过前卫线、且不能越过后线或出边线，否则移除；
  - 一局结束后，离大本营圆心最近的一方得分，得分 = 其所有比对方最近壶更靠近圆心的壶数；
  - 共 3 局，总分高者获胜。
- **AI 对手**：会瞄准大本营投壶占位，也会主动击打你占位的壶，水平带随机波动。
- **界面**：顶部比分板（当前回合高亮、剩余壶数）、力度条、局数指示、结算弹窗、重开按钮。

## 技术实现

- 单文件 `index.html`（HTML + CSS + JS 内联），无框架、无图片、无音频文件；
- Canvas 2D 渲染，逻辑坐标系 + DPR 自适应缩放，移动端触摸与鼠标均可操作；
- 物理：冰面摩擦减速、速度相关的弧线偏转、等质量弹性碰撞（子步进防穿透）；
- 音效用 WebAudio 实时合成撞击声；
- 画面：渐变冰面、冰纹、大本营四色圈、带手柄的立体壶、擦冰痕迹与扫帚动画。

## 运行

直接用浏览器打开 `index.html` 即可，无需服务器、无需联网。
