# 冰原闯关

[English](README_EN.md) · 简体中文（当前）· 繁體可在游戏内切换

100 关随机生成的冰面滑行解谜小游戏。单文件 HTML，零依赖，无需构建，直接用浏览器打开 `index.html` 即可游玩。

## 截图

### 简体中文

![冰原闯关简体中文版](screenshots/zh-CN.png)

### 繁體中文

![冰原闯关繁體中文版](screenshots/zh-TW.png)

### English

![Ice Field Quest English version](screenshots/en.png)

## 玩法

- **滑行**：按一次方向键，小人沿冰面滑行，直到撞上冰砖或边界才停下。每次按键算 1 步，**没有步数限制**。
- **冰砖**：撞第 1 次裂开；必须先滑走，再回来撞第 2 次才碎。原地连撞同一块冰无效。
- **宝箱**：走到宝箱即通关；部分关卡需先取得钥匙。
- **陷阱**：退回起点、罚时 5 秒并扣分，不失败，但要重新规划路线。
- **传送门**：成对出现，踩到立即传送并停下。后期关卡宝箱被墙隔离，必须靠传送进入。

难度来自冰砖、陷阱、传送门的摆放，不靠步数限制。

## 操作

| 操作 | 按键 |
|---|---|
| 上下左右滑行 | 方向键 或 `W` `A` `S` `D` |
| 重开本关 | `R` |
| 暂停 / 继续 | `P` |
| 上一关 / 下一关 | `[` / `]` |
| 触屏 / 鼠标 | 页面方向键按钮 |

页头可切换 **简体 / 繁體 / English**，选择会记住；关卡可跳转，成绩按关卡保存在浏览器本地。

## 运行

用浏览器直接打开 `index.html` 即可。也可把本目录放到任意静态服务器下访问：

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000/
```

无 `package.json`、无构建步骤、无外部资源请求。

## 项目结构

```text
.
├── index.html          # 游戏源码（单文件：HTML + CSS + JS + Canvas）
├── dist/index.html     # 发布副本，需与根目录 index.html 保持一致
├── drafts/             # 临时脚本占位（当前为空）
├── screenshots/        # 三语截图（zh-CN / zh-TW / en）
├── CHANGELOG.md        # 简体中文变更记录
├── CHANGELOG_EN.md     # 英文变更记录
├── README.md           # 简体中文说明
└── README_EN.md        # 英文说明
```

## 代码结构

`index.html` 内按区块组织，搜索关键字即可定位：

| 区块 / 函数 | 搜索关键字 | 职责 |
|---|---|---|
| 关卡生成与求解 | `LEVELS_START` | `LEVEL_COUNT=100`、`mulberry32()`、`buildGrid()`、`solve()`、`makeLevel()` |
| 多语言 | `const I18N` | 简体 / 繁體 / English 文案与 `{1}` 插值；语言写入 `localStorage['iceRunLang']` |
| 输入与移动 | `function slide` | `slide()` / `advance()` / `arrive()`：滑行、撞冰、陷阱、传送、宝箱判定 |
| 渲染 | `function render` | Canvas 逐帧绘制；动画时间变量用 `now`，避免遮蔽全局 `t()` |
| 成绩存储 | `BEST_KEY` | `iceRunBest_v27`；改布局或规则时需升版本键 |

关卡地图字符：`S` 起点、`C` 宝箱、`K` 钥匙、`B` 可破冰砖、`~` 陷阱、`P/Q` 传送门、`#` 墙、`.` 空地。

## 关卡生成与校验

- `makeLevel(n)` 用 `mulberry32(n*7919+20261212)` 按关号确定性生成，100 关可复现。
- `solve()` 是 BFS，状态含位置、钥匙、冰砖血量、`locked`（上次撞裂的冰砖）；`locked` 确保撞裂后不能原地再撞同一块冰。
- 候选关卡只有同时满足以下条件才采用：
  - BFS 有解且参考步数 `par >= 4`；
  - 把冰砖当空地后解法不变 → 冰砖必须参与解法；
  - 第 8 关起宝箱在隔离房间，禁用传送后无解 → 必须走 P→Q；
  - 陷阱只放在滑行落点附近，且避开陷阱仍有解；
  - 第 3 关起部分关卡需先取钥匙（`n>=3 && n%3!==1`）。
- 没有步数上限；`par` 只是参考步数，不用于判负。

## 开发与验证

抽取关卡区块后可在 Node 中跑 100 关自检：

```bash
node - <<'NODE'
const fs=require('fs');
const html=fs.readFileSync('index.html','utf8');
const block=html.match(/\/\*LEVELS_START\*\/([\s\S]*?)\/\*LEVELS_END\*\//)[1];
const api=new Function(block+';return {LEVEL_COUNT,makeLevel,solve};')();
let ok=0;
for(let n=1;n<=api.LEVEL_COUNT;n++){
  const lv=api.makeLevel(n);
  const r=api.solve(lv.map.map(s=>s.split('')),lv.needKey);
  if(r && r.d===lv.par) ok++;
}
console.log(`${ok}/${api.LEVEL_COUNT} levels solvable`);
NODE
```

预期输出 `100/100 levels solvable`。

修改 `index.html` 后：

1. 同步复制到 `dist/index.html`（两份 SHA-256 应一致）；
2. 在 `CHANGELOG.md` 与 `CHANGELOG_EN.md` 记录改动；
3. 若布局或规则改变，升级 `BEST_KEY` 与页面可见版本号，并更新 `?v=` 缓存参数。

## 多语言

- `LANGS` 与 `I18N` 定义三种语言；`t(key, ...args)` 替换 `{1}`、`{2}`。
- 新增语言需同时改：`LANGS`、`I18N`、关卡 `tip` 对象、`levelName()` / `levelTip()` 映射，以及页头按钮文案。
- 选择保存在 `localStorage['iceRunLang']`，切换语言不重置当前关卡。

## 贡献

欢迎提 Issue / PR。提交前请确认：中英 README / CHANGELOG 同步、`index.html` 与 `dist/index.html` 一致、100 关自检通过、无本机路径或凭据信息。

## 版本

当前版本 v2.8.1。完整变更记录：[简体中文](CHANGELOG.md) · [English](CHANGELOG_EN.md)。
