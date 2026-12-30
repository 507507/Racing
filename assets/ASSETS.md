# 素材清单

Racing 仓库的美术素材库。按用途分为 `characters/`（人物形象）、`loading/`（加载过渡壁纸）、`ui/`（界面控件）三类。

- 命名规则：小写 kebab-case，`类型-描述.png`，与根目录既有 `player-tricycle.png` 保持一致。
- 本清单只做登记与预览，不改动 `racing-demo.html`、`matter.min.js` 及既有资源文件名。
- 预览：浏览器打开 [preview.html](preview.html)；总览图见 [preview-overview.png](preview-overview.png)。

## characters/ 人物形象

| 文件 | 用途 | 尺寸 | 格式 | 说明 |
| --- | --- | --- | --- | --- |
| `characters/char-bowlcut-racer.png` | 人物形象 · 车手立绘 | 1453 × 1082 | PNG（不透明） | 紫色锅盖头、红鼻头，戴铆钉皮手套握拳前伸，背景为绿色公路。适合做选手卡正面、赛前挑衅镜头 |
| `characters/char-bald-brawler.png` | 人物形象 · 力量型角色 | 1112 × 1414 | PNG（不透明） | 秃顶卷发胖大叔、白色背心，油画厚涂，蓝紫暗背景。竖构图，适合全身/半身立绘位 |
| `characters/char-leather-lady.png` | 人物形象 · 女性角色 | 1112 × 1414 | PNG（不透明） | 黑色齐刘海短发、皮夹克，酒馆中举杯，暖橙灯光。竖构图，适合角色选择页右侧立绘 |

## loading/ 加载过渡壁纸

| 文件 | 用途 | 尺寸 | 格式 | 说明 |
| --- | --- | --- | --- | --- |
| `loading/loading-tavern-party.png` | 加载过渡壁纸 | 1450 × 1085 | PNG（不透明） | 酒馆狂欢群像、迪斯科球、紫蓝色调，与人物立绘同一世界观。横幅偏横向，中上部与顶部有压暗区，可叠标题/进度条 |

## ui/ 界面控件

| 文件 | 用途 | 尺寸 | 格式 | 说明 |
| --- | --- | --- | --- | --- |
| `ui/progress-bar-tricycle.png` | 进度条显示 | 2034 × 773 | PNG（透明通道） | 左侧 “LOADING...” 手写标题，中部橙色填充条 + 深色底槽，右端三轮摩托与扬尘。透明背景，可整图叠在加载壁纸上 |

## 使用提示

- `ui/progress-bar-tricycle.png` 保留 alpha 通道，需以 PNG 方式加载，不要转成 JPG。
- 底槽横向范围约 x=62–1928，纵向约 y=298–488；示例里的橙色填充占 x≈176–1271，约底槽宽度的 65%。做动态进度时以底槽区间为 0–100%，用遮罩或裁剪拉伸填充段。
- 人物图均为不透明矩形，接入 HUD 或卡片时需自行做圆角/遮罩裁切。
