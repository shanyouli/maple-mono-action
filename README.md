# Maple Mono 自定义构建

<!-- upstream-commit:start -->
> 构建对应上游源码：[`ca6ddba`](https://github.com/subframe7536/maple-font/commit/ca6ddbae9fddddb5ab906352ee35752ac8e9f420)。
<!-- upstream-commit:end -->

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

```bash
# 静态产物
cp config/build-static.json config.json
python build.py --cjk-both --archive

# 中文可变产物；--cache 复用第一遍结果
cp config/build-variable.json config.json
python build.py --cjk-both --archive --cache
```

`config/build-static.json` 与 `config/build-variable.json` 保存所有当前构建命令中可由上游 `config.json` 表达的设置，包括 CJK locale、NF/CJK 可变模式、字宽、格式、行高、字重映射及 OpenType 特性冻结。CN locale 的 `language` 覆盖单独保存在 `config/cjk-cn.json`，workflow 会合并到上游 `sources/cjk/cn/config-cn.json`。

`--cjk-both`、`--archive`、`--cache` 和预检用的 `--dry` 没有对应的上游 `config.json` 设置，因此仍作为命令行参数。上游 `language` 配置会同时写入 CJK 字体的 `slng` 和 `dlng`。

| 配置 | 选择 | 说明 |
|---|---|---|
| `config/build-static.json` | ✅ | 静态构建配置；Nerd Font 已启用，CJK 为静态输出 |
| `config/build-variable.json` | ✅ | 中文可变构建配置；Nerd Font 与 CJK 均输出可变字体 |
| `config/cjk-cn.json` | ✅ | CN locale 的 `language: Latn, Hans, ja`，由上游配置流程生成语言元数据 |
| `--cjk-both` | ✅ | 上游尚无对应 JSON 字段；同时构建 CN 无图标版与 NF CN 版 |
| `--archive` / `--cache` / `--dry` | ✅ | 归档、缓存和预检运行控制，不属于构建配置 |
| `--cjk-hinted` | ❌ | 中文 auto-hint 保持默认关闭：仅低 DPI + Windows GDI 小字号有收益，高 DPI 下会引入形变且显著延长构建时间 |
| 中文间距 | 默认 2:1 | 不启用 `cjk.narrow`，避免破坏等宽识别 |
| 字形风格 | Maple 默认 | 不启用 `--normal`（JetBrains 风格预设） |
| 连字 | 全部保留 | 不启用 `--no-liga` / `--remove-tag-liga` |

> `patches/sitecustomize.py` 仍用于补齐 CJK 字体的 U+F900 cmap 兼容映射和去除字体名中的 NR 后缀；`slng` 不再由补丁修改。CI 会在正式构建前校验补丁并通过两遍 `--dry` 验证构建配置。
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

> 构建期（归档前）仍会通过 runtime patch 为 fonts/ 下 CN 字体补齐 cmap 映射：`U+F900 → 与 U+4E92（互）相同的字形`，不新增轮廓。macOS Emacs 的 `han` 字体匹配需要包含代表字 U+3410/U+4E10/U+5B57/U+FE30/U+F900；上游 CN 构建缺少 U+F900 时可能导致字体回退。若补齐失败，归档会停止。
>
> `meta.slng` / `meta.dlng` 不再由字体补丁改写。workflow 将本仓库的 `config/cjk-cn.json` 合并到上游 CN locale 配置；该配置中的 `language` 由上游写入 `slng` 与 `dlng`。Doom UTF-8 会话的 Emacs Han fontset 会优先尝试 `lang 'ja`，因此 CN 字体声明 `ja`。若启动时序仍导致回退，可在 Emacs 配置中显式绑定：
> `(set-fontset-font t 'han (font-spec :family "Maple Mono NFM CN") nil 'prepend)`。

> 压缩包文件名以上游实际输出为准，`--archive` 打包时自动附上 config 与 license。

## 补丁维护与验证

补丁源码位于 `patches/`。CI 使用当前 workflow 对应提交的补丁，归档时只负责验证并补齐 U+F900 cmap 与字体命名；`slng` 由上游 CN locale 配置负责。

补丁失效时，根据 Actions 错误及 Job Summary 检查上游 resolver、identity 字段或归档入口是否变化。若上游已经支持全部 CJK 代表字，可评估移除对应 cmap 修补；缺少同形参照或其它代表字时则停止归档，不会产出已知不兼容的字体包。

本地回归测试覆盖启动失败、NR 命名、CJK cmap 映射及幂等性、缺少 meta 表时的归档行为、workflow 配置与 shell 语法：

```bash
uv run --with fonttools --with pyyaml python -m unittest discover -s tests -v
uv run --with ruff ruff check patches/sitecustomize.py tests/test_runtime_patch.py
```

测试使用模拟上游模块和最小字体，不替代对最新上游源码的完整构建验证。

## 调整配置

编辑 `config/build-static.json` 或 `config/build-variable.json`，调整对应构建的上游 `config.json` 选项；CN 语言元数据覆盖位于 `config/cjk-cn.json`。仅上游没有 JSON 配置项的行为继续使用 workflow 命令行参数。

可按需调整的上游选项包括：

- `cjk.narrow`：中文紧凑间距（代价：不再被识别为严格等宽字体）
- `cjk.use_hinted`：对最终静态中文包做 auto-hint（低 DPI Windows 才有收益）
- `use_hinted`：改用未 hint 的拉丁 base（高 DPI / Retina / macOS 下观感更干净）
- `feature_freeze`：冻结更多 OpenType 特性（特性清单见上游 `sources/schema.json`）
- `cjk.scale_factor`：放大中文字形，例如 `[1.03, 1.0]`
- `nerd_font.propo`：NF 图标改为可变宽度，适合非等宽场景
- `remove_tag_liga`：移除 `[TODO]` 等纯文本标签连字
- `line_height`：行高系数。当前值 `0.85`（约 1.122 em）依据 Cascadia Code Bold `0.880`、Fantasque Sans Mono Nerd Font Mono Regular `0.795`、PragmataPro Liga Regular `0.831`、LXGW WenKai Mono `0.886` 的均值与中位数选取；部分 NF 图标轮廓超出该垂直指标，是否重叠或裁切取决于目标应用。
- `formats`：例如设为 `["ttf", "woff2"]` 可额外输出 woff2
- `--cjk-both`、`--archive`、`--cache`、`--dry`：这些没有上游 `config.json` 等价项，保持命令行传入

> ⚠️ 上游 `variable` 分支为 V8 开发版，构建行为与产物命名可能随上游变动。
