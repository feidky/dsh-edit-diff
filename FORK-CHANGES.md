# Fork changes vs upstream

基线：senyayume/dsh-edit-diff @ e14a84b (0.7.1)

- **0.4 兼容声明**（de89571）：primitives peer 加 `>=0.3.0-0 <0.5.0-0` 分支；react 上限 `<19`→`<20`
- **apply_patch 工具卡**（de89571）：TOOL_KEYS 接管 + titleKeyOf 归 edit 标题
- **diff 正文可选中复制**（7bbee7a）：`.dsh-edit-diff-scroll` 加 `user-select:text`（反转宿主轮末容器禁选）
- **diff 字体加大两号**（d529803）：`calc(var(--dsh-code-font-size,11px) + 2px)`
- **turn 卡多文件同时展开**（0ed8e87）：`openPath` 单值改 `openPaths` Set——审查按钮不再互斥，A/B 可同时展开
