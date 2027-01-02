# Fork changes vs upstream

基线：senyayume/dsh-edit-diff @ e14a84b (0.7.1)

- **0.4 兼容声明**（de89571 加 0.4 分支，9e3f02e 收敛为单一区间）：primitives peer `>=0.1.0-0 <0.5.0-0`（宿主 includePrerelease 语义下与分段写法逐点等价）；react 上限 `<19`→`<20`
- **apply_patch 适配**（de89571；轮末卡多文件计数修复 aec3db1）：TOOL_KEYS 接管 + titleKeyOf 归 edit 标题；轮末卡侧曾只计一个文件——上游 `appendChanged` 只取 `hunks[0].path` 建 entry、整批 hunks 塞进同一 entry（上游 TOOL_KEYS 全是单文件工具、一次调用恒单 hunk，假设成立），fork 打开 apply_patch 多文件多 hunk 后暴露，改为**每 hunk 一个 entry**（`entry.path` 取自该 hunk、`entry.diffs` 恒单元素，空/全非法 path 保持 state identity），归并仍由 `mergeChangedFiles` 按 path 做，下游零改动
- **diff 正文可选中复制**（7bbee7a）：`.dsh-edit-diff-scroll` 加 `user-select:text`（反转宿主轮末容器禁选；9e3f02e 补 `-webkit-` 前缀）
- **turn 卡多文件同时展开**（982a5e3）：`openPath` 单值改 `openPaths` Set——审查按钮不再互斥，A/B 可同时展开
- **字号设置界面**（9e3f02e；吸收 5a8c089 的字体加大两号）：`--dsh-edit-diff-font-size` 变量 10–20px、默认 12（CSS 兜底同值）；行高 = 字号 + 8px（字号 ≤13px 时由行的 22px min-height 地板决定）；`plugins.bundle.config` 槽设置卡（左标签右输入框、无按钮）+ host 半体 `Config` schema 经 configForms 读写，400ms 去抖合并写入、失败回滚；devDep 供 fork 本地 npm install 后跑 host 测试
- **换行设置**（9216ed4）：`--dsh-edit-diff-white-space` 等 4 个变量驱动（关态 = 上游原样）；设置卡第二行 checkbox；开态行变三列 grid `[标记 2ch][行号][正文]`（标记在前与上游行内流一致）悬挂缩进、`overflow-wrap:break-word`、path 行贴左。行号列 `minmax` 随内容生长（4 位行号不折行）。**顺带修复**：`flex-shrink:0`——字号 ≥15 且行数 >13 时上游会把行压回 22px min-height 导致文字重叠，此修复在关态也生效（默认字号 12–14 与上游零差异）
