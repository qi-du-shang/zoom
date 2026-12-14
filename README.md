# ZOOM · The Flash S2 — 雨夜单页

《闪电侠》第二季 Zoom（Hunter Zolomon）的交互式单页场景：雨夜、深蓝天穹、贴身的蓝色 Speed Force 电弧。
纯前端单文件实现，基于 Three.js，电脑与手机自适应。

## 特点

- **单文件**：`zoom.html` 内联了全部 CSS / JS，模型以 base64 内嵌，拷一个文件就能跑
- **带骨骼动画的模型**：7.4MB 原版，22 根骨骼 + 5 段动画，贴图原样保留
- **动作切换**：底部胶囊按钮在「静止 / 待机 / 行走 / 奔跑 / 挥手 / 跳跃」间切换，静止回到模型自带绑定姿势，其余播放 glb 内动画；键盘 1~6 也可切换
- **蓝色闪电系统**：区域权重 + 局部随机，胸口 / 肩背 / 腰胯为高频生成区，四肢较低，手掌与脚尖最低；每条弧的起点、条数、分叉、粗细、寿命、闪烁节奏、亮度都独立随机
- **交互**：鼠标或手指拖动 360° 旋转，滚轮或双指缩放（0.6× ~ 2.4×）
- **自适应**：窗口尺寸变化自动重算相机与渲染比例，手机上按低配模式降密度

## 部署到 GitHub Pages

GitHub Pages 需要仓库根目录有一个 `index.html` 作为入口，两种方式任选：

**方式一：改名上传**

```bash
mkdir zoom-flash && cd zoom-flash
git init
# 把 zoom.html 复制进来并改名为 index.html（README.md 一起放进来）
cp /path/to/zoom.html ./index.html
cp /path/to/README.md ./
git add .
git commit -m "Zoom rain-night scene"
git branch -M main
git remote add origin git@github.com:<你的用户名>/<仓库名>.git
git push -u origin main
```

仓库里最终只有两个文件，体积约 8 MB：

```
<你的仓库>/
├── index.html   # 就是 zoom.html 改的名，单文件含全部代码与模型
└── README.md
```

**方式二：保留原文件名**，在仓库根目录额外放一个跳转页 `index.html`：

```html
<!doctype html>
<meta charset="utf-8">
<meta http-equiv="refresh" content="0; url=./zoom.html">
```

然后在仓库 **Settings → Pages** 里把 Source 设为 `Deploy from a branch`，分支选 `main`、目录选 `/ (root)`，保存后等 1~2 分钟即可通过
`https://<你的用户名>.github.io/<仓库名>/` 访问。

> 文件大小约 8 MB，远低于 GitHub 单文件 100 MB 的限制，直接 push 即可，不需要 Git LFS。
> 若你的仓库还配置了 Actions 自动部署，把 `index.html` 放进发布目录（如 `public/`）再调整工作流路径。

## 本地运行

直接双击 `zoom.html` 即可（`file://` 下也能渲染，因为模型与代码都在文件内部）。
想用本地服务看：

```bash
python3 -m http.server 8000
# 浏览器打开 http://127.0.0.1:8000/zoom.html
```

## 文件结构

```
zoom-flash/
├── zoom.html        # 成品，单文件（上传 GitHub Pages 时改名为 index.html）
└── README.md
```

`zoom.html` 内部就是三段：`<style>` 样式、`<script type="module">` 场景代码、以及内嵌的模型 base64 字符串，
没有外部图片、音频或 `.glb` 依赖。内嵌的模型来自 `Zoomwith_rigged.glb`（22 骨骼 / idle·walk·run·wave·jump）。

## 实现要点

- **场景**：球形天穹（`SphereGeometry` + `BackSide`）代替平面天幕，360° 旋转不露边；无城市楼体、无速度流，只保留雨丝与人物
- **雨**：`Points` + 自定义着色器，跟随相机做循环下落
- **模型加载**：`GLTFLoader` 读内嵌 base64，加载后按 `Box3` 自动归一化到 1.88 m 身高、水平居中、脚底贴地，避免依赖建模时的尺度
- **闪电**：在模型表面顶点上采样锚点（遍历 mesh 的 `position` 并乘 `matrixWorld`），按归一化高度与横向距离分带成「胸背 / 肩 / 腰胯 / 前臂 / 大腿 / 小腿 / 手 / 脚 / 头」；每次发射先用区域权重抽区域，再从该区域的点集里随机取起点，方向以「沿表面向下流淌 + 横向铺开 + 少量外扩」合成
- **单条弧**：三层结构——冰白实心芯管 + 电蓝外管 + 深蓝线段外晕，材质每条克隆，便于各自淡出；分叉概率、分叉条数、弯折幅度、粗细倍率都按条随机
- **去同步**：每条弧有自己的寿命、闪烁频率、相位与亮度增益，并给出生时间加 0~50 ms 抖动，所以不会整片一起亮灭
- **渲染**：`UnrealBloomPass` 做辉光，`bloom.strength` 随速度呼吸；检测到低配（软件渲染 / 移动端）自动切 `COARSE` 模式

## 可调参数

都在 `zoom.html` 里搜索 `function attachZoomBlueLightning` 找到（单文件内联，无独立 js）：

| 参数 | 含义 | 当前值 |
| --- | --- | --- |
| `anchors[].w` | 各区域生成权重 | 胸 / 肩 / 腰胯 / 手 同一量级，大腿、小腿、前臂略高 |
| `anchors[].kind` | 发射逻辑分支 | `torso` / `limb` / `tip`（手、脚、头） |
| `baseRate` | 静止时每秒电弧数 | 44（低配）/ 95（桌面） |
| `lenMin~lenMax` | 弧长占身高的比例 | 躯干 `0.05~0.08`，四肢 `0.045~0.085`，手脚头 `0.015~0.045` |
| `lifeMin~lifeMax` | 单条弧的存活时长（秒） | `0.05~0.12`（每条再乘 0.7~1.45 随机） |
| `burstEveryMin~Max` | 爆发闪光的间隔（秒） | `0.8~2.0` |
| `bloomStrength` | 辉光强度 | 0.95（低配）/ 1.1（桌面） |
| 管径 | `makeBolt` 里的 `0.0028` / `0.0095` × 粗细倍率 | 躯干与手同为 0.28~0.5 |

调试时页面暴露了钩子（浏览器控制台可用）：

```js
window.__zl.burst(3)   // 手动触发一次爆发
window.__zl.emit(1)    // 手动补一条电弧
window.__zl.live       // 当前存活的电弧列表
```

## 说明

- 依赖通过 jsDelivr 加载 Three.js（约 150 KB），**需要联网**；模型与全部代码在文件内部，不依赖网络
- 角色模型与《闪电侠》相关素材版权归 DC / Warner Bros. 及原模型作者所有，本项目仅作个人学习与非商业展示，请勿商用
- 动画来自 `Zoomwith_rigged.glb` 自带的 idle / walk / run / wave / jump 五段；走跑为原地循环，落地时会把支撑脚压回地面
- 模型与动画版权归 DC / Warner Bros. 及原作者，仅供个人学习与非商业展示

> （注：部分内容由豆包 AI 生成）
