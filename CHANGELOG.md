# 更新记录

版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。0.x 阶段的接口仍可能变化。中英文仓库版本一致。

## [0.3.0] - 2026-12-01

### 新增

- 新增「祭红釉」`jihong-glaze`：五张已审核示例图，附釉色、材质和史实边界说明。
- 新增「千里江山」`qianli-jiangshan`：中英文 Skill、五张已审核的现代设计示例、资源索引与史料边界说明。
- 全部 16 个 Skill 增加“默认字体”标准章节：标题加粗宋体，正文及其他文字黑体、字重按层级调整；同步 `default_prompt`、`DESIGN-PRINCIPLES.md`、README、贡献指南与发布清单，并由校验脚本核对。

### 变更

- 移除各风格中与默认字体冲突的字体表述（包括汝窑原“正文宋体”要求）；多语言章节改为只规定其他文字的字体替代。
- README 与横幅更新为 15 种风格。
- Skill 版本：`ruyao-blue-slide-design` `2.8.0`、`jianzhan-yaobian` `2.2.0`、`ming-forbidden-city` `2.6.0`、`tiantan-qinian` `2.2.0`、`tang-timber-architecture` `2.3.0`；`jihong-glaze` 与 `qianli-jiangshan` 首发 `0.1.0`；其余 Skill 与导入工作流 `0.3.0`。

## [0.2.2] - 2026-11-26

### 修正

- 处理 `KNOWN-ISSUES.md` 全部 20 项：修订 15 张示例图，其余补充来源记录。
- 改写超出来源的表述（官窑、钧窑、徽派村落、闽南院落、天坛重建、佛光寺）；删除无法核实的图内脚注与书目题名。
- 汝窑窑址页移除地图，并新增独立结束页；移除天坛失效来源链接。
- 版本：`ruyao-blue-slide-design` `2.7.1`、`guan-ice-crackle` `0.2.2`、`junyao-kiln-transformation` `0.2.2`、`jianzhan-yaobian` `2.1.1`、`ming-forbidden-city` `2.5.1`、`tiantan-qinian` `2.1.1`、`palace-caisson` `0.2.2`、`tang-timber-architecture` `2.2.1`、`song-dougong` `0.2.2`、`huizhou-architecture` `0.2.2`、`dunhuang-caves` `0.2.2`、`minnan-red-brick` `0.2.2`。

## [0.2.1] - 2026-11-26

### 变更

- 各 Skill 改为独立版本号。为反映此前多轮修订，调整：汝窑天青 `2.7.0`、建盏曜变 `2.1.0`、明代故宫 `2.5.0`、天坛祈年 `2.1.0`、唐代木构 `2.2.0`。

### 修正

- 多语言规则要求用户原文逐字符一致（含标点），并在交付前按画面实际文字核对。
- 徽派 Skill 增加取景边界：不生成整座建筑或完整院落实景，整页限定黑白灰。

## [0.2.0] - 2026-11-26

### 新增

- 全部 14 个 Skill 增加“多语言生成”规则：输出语言选择、原文保护、版面、字体、阅读方向与风格一致性。
- `DESIGN-PRINCIPLES.md` 全局设计规范、`VERSION` 与本更新记录。
- 校验多语言章节、版本号一致性与两仓文件清单。
- `install.sh` 增加 `--platform` 与 `--project` 参数。
- `tooling/package_doubao.py`：按豆包限制逐个打包风格 Skill（需 libwebp）。
- 安全政策、行为准则、Issue/PR 模板与自动校验 CI。
- README 横幅与页眉；贡献许可说明；工作流附带两种语言的多语言标准章节。

### 变更

- Skill 描述与汝窑字体规则不再限定中文演示文稿。
- 输出语言依据用户输入自动决定，不锁定语言，也不固定追问。
- 校验脚本提示改为中英双语。
- README 平台兼容表按发现、调用、资源读取、生成能力分列。
- 校验脚本增加根目录文档、版本页眉、示例数量、目录字段与发布日期检查。

### 修正

- 汝窑英文版 Skill 与中文版对齐；移除指向馆方首页的无效来源条目。

## [0.1.0] - 2026-11-26

### 新增

- 首次公开发布：13 个风格 Skill 与新风格导入工作流，位于 `.agents/skills/`。
- 安装脚本、校验脚本、MIT 与 CC BY 4.0 许可说明、已知问题清单。
