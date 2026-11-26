# Maple Mono 自定义构建

通过 GitHub Actions 从上游 [subframe7536/maple-font](https://github.com/subframe7536/maple-font) 的 `variable` 分支（V8 开发版）自动构建自定义 Maple Mono 字体。无需 fork 上游仓库。

## 使用

1. 将本仓库推送到你的 GitHub 仓库。
2. 进入仓库 **Actions** 页面，若提示禁用则先启用 workflows。
3. 选择 **🍁 Build Maple Mono** → **Run workflow** 手动触发；或等待每周六 01:00（北京时间）定时构建。
4. 构建完成后：
   - **Actions → 该次运行 → Artifacts** 下载（保留 30 天）；
   - 或 **Releases** 页面下载 `v8-<上游短SHA>` 版本（永久保留，可追溯到上游源码 commit）。

定时构建时若上游 `variable` 分支无新提交，将自动跳过；手动触发时可勾选 `force` 强制重建。

## 构建配置

```
# 第一遍：静态输出（含静态 NF 8×2，为静态 NF-CN 合并提供 base；上游要求 NF 可变必须与 CJK 可变同遍，故 --nf-variable 只能在第二遍）
python build.py --cjk cn --cjk-both --nf --legacy-thin-weight-class --width narrow --format ttf --line-height 0.85 --feat cv02,cv03,cv05,cv09,cv10,ss03,ss07,ss08,ss09,ss10,ss11 --archive
# 第二遍：可变输出（NF 可变 + 中文可变；--cache 复用第一遍产物）
python build.py --cjk cn --cjk-both --nf --legacy-thin-weight-class --width narrow --format ttf --line-height 0.85 --feat cv02,cv03,cv05,cv09,cv10,ss03,ss07,ss08,ss09,ss10,ss11 --nf-variable --cjk-variable --archive --cache
```

> 运行时补丁维护在仓库根目录的 [`patches/sitecustomize.py`](patches/sitecustomize.py)，不再由 workflow 动态生成。
> 本地复现时，请在上游 `maple-font` 根目录运行，并把本仓库补丁目录的绝对路径加入 `PYTHONPATH`：
> `PYTHONPATH=/path/to/maplemono/patches MAPLE_NR_PATCH=1 python build.py ...`。
> CI 会在正式构建前检查补丁文件、语法及上游挂接点，并用两遍 `--dry` 验证实际命名解析；
> 初始化或命名补丁失效时立即终止，不进入字体构建。归档前若 CJK 映射无法补齐或自检失败，
> 则停止归档及发布。在 Actions 错误与 Job Summary 中会提示更新补丁，不会静默跳过失败。

| 配置 | 选择 | 说明 |
|---|---|---|
| `--width narrow` | ✅ | 字形宽度 550（默认 600） |
| `--nf` | ✅ | Nerd Font 图标（默认已开启，显式声明） |
| `--nf-mono` | ❌ | NF 图标强制单宽（默认图标宽度约 1.6–1.8 cell），终端列对齐更稳|
| `--nf-variable` | ✅ | NF 以可变字体输出，替代「8 字重 × 2」的静态组合（仅第二遍） |
| 字体名补丁 | ✅ | [`patches/sitecustomize.py`](patches/sitecustomize.py) 中的构建期补丁（不改上游源码）去掉 family 名中的 NR 后缀：保留 narrow(550) 宽度，但字体名为 Maple Mono / NF / CN / NF CN；补丁失效时停止构建并提示维护 |
| `--legacy-thin-weight-class` | ✅ | Thin/ExtraLight 用 250/275 老式 weightClass，规避 Windows JetBrains IDE 的 GDI 假粗 |
| `--cjk cn` | ✅ | 简体中文版（含常用繁中/日文区段） |
| `--cjk-both` | ✅ | 同时产出 CN 无图标版 + NF CN 有图标版 |
| `--format ttf` | ✅ | 仅静态 ttf（拉丁可变字体默认总是构建） |
| `--line-height 0.85` | ✅ | 因原始 Maple 行高为 1.32 em、与你偏好的字体行高观感差距较大，故按 Cascadia Code、Fantasque Sans Mono、PragmataPro Liga、LXGW WenKai 四种参考值重新评估；均值约 0.848、中位数约 0.856，取 0.85（约 1.122 em）。NFM-CN 中部分 NF 图标轮廓超出该垂直指标，图标不做变形压缩，需在目标应用验证重叠/裁切 |
| `--cjk-variable` | ✅ | 第二次构建，中文输出为可变字体 |
| `--feat cv02,cv03,cv05,cv09,cv10,ss03,ss07,ss08,ss09,ss10,ss11` | ✅ | Playground 实测选定：`a/i/g/7/Z z` 替代字形 + 标签任意大小写 + 箭头/等号类连字增强 |
| `--cjk-hinted` | ❌ | 中文 auto-hint 保持默认关闭：仅低 DPI + Windows GDI 小字号有收益，高 DPI 下会引入形变且显著拉长构建时间 |
| 中文间距 | 默认 2:1 | 未加 `--cjk-narrow`（会破坏等宽识别） |
| 字形风格 | Maple 默认 | 未加 `--normal`（JetBrains 风格预设） |
| 连字 | 全部保留 | 未加 `--no-liga` / `--remove-tag-liga` |

## 产物结构

```
static/                      第一次构建（静态）
├── MapleMono-*.zip          纯拉丁，8 字重 × 直/斜体
├── MapleMono-Variable-*.zip 纯拉丁可变字体（单文件全字重）
├── MapleMono-NF-*.zip       + Nerd Font 图标
├── MapleMono-NF-CN-*.zip    + 简体中文 + 图标
└── MapleMono-CN-*.zip       + 简体中文（无图标）
variable/                    第二次构建（中文可变）
└── MapleMono-CN-Variable-*.zip 等中文可变字体包
```

> 基于 `--nf-variable`，NF 家族会以可变字体形式产出（而非 8 字重静态组合）；实际命名以首次运行后的产物清单为准。

> 构建期（归档前）会对 fonts/ 下所有 CN 字体做两项修补，均已存在时跳过且不改写文件：
>
> 1. cmap 补 `U+F900 → 与 U+4E92（互）相同的字形`。这是 CJK 兼容表意文字的标准统一关系，不新增轮廓。
>    目的：macOS 的 Emacs (macfont 后端) 对 script `han` 的字体匹配要求 charset 为代表字超集
>    （U+3410/U+4E10/U+5B57/U+FE30/U+F900），上游 CN 构建缺 U+F900，导致 `find-font (:script 'han)`
>    对任何中文字体都失败、fontset 回退异常（中文落到系统字体）。补齐后 `:script 'han` / `cjk-misc`
>    均可正常命中。若 Emacs 侧仍遇启动时序导致的回退异常，另需在配置中显式绑定：
>    `(set-fontset-font t 'han (font-spec :family "Maple Mono NFM CN") nil 'prepend)`。
> 2. `meta` 表的 `slng`（Supported Languages）追加 `ja`，`dlng` 与既有标签保持原样。
>    目的：Doom 使用 `UTF-8` 语言环境时，Emacs 的默认 Han fontset 把 `:lang 'ja` 候选排在 `:lang 'zh`
>    之前，Core Text 按语言匹配字体，原 Maple 只声明 `Latn, Hans`（Core Text 报告 `ja` 不匹配）
>    于是该候选落空并回退到系统字体；追加 `ja` 后 Maple 能通过先行候选并被实际选中（已实测）。
>    仅加 `zh` 无效，因为更早的 `ja` 候选先被其它字体命中。CN 字体实测已覆盖 CLDR `ja` 主
>    （2311/2311）与辅助（75/75）字符集及 JIS X 0208 二级汉字，此声明是对现有覆盖的描述。
>    诊断过程见 `~/.config/doom/docs/references/maple-font-fallback-diagnosis.md`。
>    `meta`/`slng` 缺失时停止归档，避免静默产出无法通过语言匹配的字体。

> 压缩包文件名以上游实际输出为准，`--archive` 打包时自动附上 config 与 license。

## 补丁维护与验证

补丁源码位于 `patches/`，与 `.github/` 同级。workflow 只负责检出、校验和加载文件，
不再包含 Python 补丁实现。CI 使用当前 workflow 对应提交的补丁，以避免脚本与配置版本不一致。

补丁失效时，根据 Actions 错误及 Job Summary 检查上游 resolver、identity 字段或归档入口是否变化，
更新 `patches/sitecustomize.py` 后重新运行。上游若已支持全部 CJK 代表字、且 `meta.slng` 已含 `ja`，
对应修补自动跳过；若缺少同形参照或其它代表字、缺少 `meta`/`slng` 表，则停止归档，
不会继续产出已知不兼容的字体包。

本地回归测试覆盖启动失败、NR 命名、CJK 映射与 `lang 'ja'` 落盘及幂等性、失败时阻止归档，
以及 workflow shell 语法：

```bash
uv run --with fonttools --with pyyaml python -m unittest discover -s tests -v
uv run --with ruff ruff check patches/sitecustomize.py tests/test_runtime_patch.py
```

测试使用模拟上游模块和最小字体，不替代对最新上游源码的完整构建验证。

## 调整配置

编辑 [`.github/workflows/build-maple.yml`](.github/workflows/build-maple.yml) 顶部的 `BUILD_ARGS` 环境变量即可。常用可选项：

- `--cjk-narrow`：中文紧凑间距（代价：不再被识别为严格等宽字体）
- `--cjk-hinted`：对最终静态中文包做 auto-hint（低 DPI Windows 才有收益）
- `--no-hinted`：改用未 hint 的拉丁 base（高 DPI / Retina / macOS 下观感更干净）
- `--normal`：JetBrains Mono 风格预设（斜线 0、去除个性化字形）
- `--feat zero,cvXX,ssXX,...`：冻结更多 OpenType 特性（特性清单见上游 `sources/schema.json`）
- `--cjk-scale-factor 1.03`：放大中文字形（>1 放大，缓解「中文字间距偏大」；也可写成 `1.03,1.0`）
- `--nf-propo`：NF 图标改回可变宽度（覆盖 `--nf-mono`，适合非等宽场景）
- `--remove-tag-liga`：移除 `[TODO]` 等纯文本标签连字
- `--line-height 1.1`：行高系数。将原始 Maple Mono 的 1.32 em 调低，是为了缩小它与偏好字体之间的行距差距、让 Maple 更接近这些字体的观感。当前值 `0.85`（约 1.122 em）基于四种参考字体换算值的均值与中位数选取：Cascadia Code Bold `0.880`（1.162 em）、Fantasque Sans Mono Nerd Font Mono Regular `0.795`（1.049 em）、PragmataPro Liga Regular `0.831`（1.097 em）、LXGW WenKai Mono `0.886`（1.170 em）；均值约 `0.848`，中位数约 `0.856`。部分 NF 图标超出 `0.85` 对应的垂直指标；保留图标原形，实际重叠或裁切取决于目标应用。
- `--least-styles`：只构建 Regular/Bold/Italic/BoldItalic 四个样式
- `--format ttf,woff2`：额外输出 woff2（供网页/在线 IDE 使用，体积约为 ttf 的一半）

> ⚠️ 上游 `variable` 分支为 V8 开发版，构建行为与产物命名可能随上游变动。
