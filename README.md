# ⚽ FC 3D Football

> Three.js 5v5 足球对战手游 · FIFA 风手感 + 真实球物理
> A 5v5 3D football game in the browser — FIFA-style controls, real ball physics.

## 玩法 / How to play

- **虚拟摇杆**移动，**射门**按住蓄力（力度条三色）、松开射门，摇杆上下控制射门角度与弧线
- **传球 / 直塞**：按下显示传球箭头与接球人指示圈，直塞有前插提前量
- **冲刺**消耗体力条，**抢断**上抢（有犯规风险），**换人**切换到离球最近的队友
- 键盘：WASD 移动、空格蓄力射门、E 传球、R 直塞、F 抢断、Q 换人、Shift 冲刺、P 暂停
- 每半场 90 秒，上下半场，终场结算胜负；暂停菜单可选难度（简单/普通/困难）与重开

## 功能 / Features

- **真实物理（手写引擎）**：重力、弹跳衰减、滚动摩擦、草地减速、空气阻力、马格努斯弧线、门柱/横梁/球员碰撞反弹
- **FIFA 风手感**：蓄力射门条、传球指示箭头、头顶指示圈、体力系统、转播式比分牌
- **对战 AI**：红队带球推进、被逼抢传球、禁区射门、双人压迫防守；蓝队队友自动跑位接应
- **守门员**：预判球路扑救动画（侧扑倾斜+伸手）、接球后大脚开球
- **比赛流程**：攻防转换、进球慢镜庆祝+彩带、出界/球门球/犯规重置、半场计时、胜负结算
- 三种视角（跟随/转播/俯视）、看台氛围、球网、禁区线、移动端触控优化

## 技术 / Tech

单文件 HTML + Three.js（CDN），无构建步骤，打开即玩。物理为手写轻量引擎，无第三方物理库。

Single-file HTML + Three.js via CDN. Hand-written lightweight physics, no build step.

## 在线预览 / Live demo

https://liangtian943.github.io/fc-3d-football/

## License

MIT
