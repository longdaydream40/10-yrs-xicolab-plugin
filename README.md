# 10 yrs. Matte Cel Style — XIcolab Plugin

符合 [**XIcolab 插件协议 v1**](https://github.com/longdaydream40/XI-colab-plugin-protocol)（[`xicolab-plugin.json`](xicolab-plugin.json)）的声明式 ComfyUI 画风插件包，用于在 **Krea 2 Turbo** 上复现《10 yrs.》独立动画短片的**哑光双色赛璐璐 + 胶片 MV 后期风格**。

## 一键导入 XIcolab

在 XIcolab（Web / Windows / Android）的**插件中心**直接粘贴本公开仓库地址即可：

```text
https://github.com/longdaydream40/10-yrs-xicolab-plugin
```

XIcolab 将自动完成：
1. 同步两套工作流至 `workflows/10-yrs-matte-cel/`
2. 同步 3 张无水印标准参考图至 `input/10-yrs-matte-cel/`
3. 安装锁定 Commit 的自定义节点 [`nkxx188/ComfyUI-Krea2-StyleTransfer`](https://github.com/nkxx188/ComfyUI-Krea2-StyleTransfer)（`b30d495ab7e5626a2effc72a071430297643b718`）
4. 按 SHA-256 校验从 `Comfy-Org/Krea-2` 下载所需 FP8/VAE 权重到 Google Drive

## 包含内容

- **[`xicolab-plugin.json`](xicolab-plugin.json)**：XIcolab v1 清单（`id: 10-yrs-matte-cel`，推荐 `L4` / 最低 `16 GB` VRAM）
- **工作流（`workflows/`）**：
  - [`workflows/krea2_10yrs_single_ref_postfx.json`](workflows/krea2_10yrs_single_ref_postfx.json)：单参考图主力工作流（Mood A / Mood B 切换 + 全内置胶片后期链）
  - [`workflows/krea2_10yrs_dual_ref_postfx.json`](workflows/krea2_10yrs_dual_ref_postfx.json)：双参考图阶段混融实验工作流（`first_phase_ratio = 0.75`）
- **去水印标准参考图（`style_refs/`）**：
  - `ref_01_moodA_closeup_1x1.png`（1024×1024）
  - `ref_02_moodA_snow_16x9.png`（832×468，16:9）
  - `ref_03_moodB_sunset_16x9.png`（832×468，16:9）
- **画风拆解与调参手册**：[`docs/krea2-matte-cel-style-guide.md`](docs/krea2-matte-cel-style-guide.md)

## 纯本地 ComfyUI 手动使用

1. 安装 [`nkxx188/ComfyUI-Krea2-StyleTransfer`](https://github.com/nkxx188/ComfyUI-Krea2-StyleTransfer) 到 `ComfyUI/custom_nodes/` 并重启 ComfyUI。
2. 将 `style_refs/` 下的 PNG 复制到 `ComfyUI/input/10-yrs-matte-cel/`（或在 `LoadImage` 节点重新选择图片）。
3. 拖入 `workflows/krea2_10yrs_single_ref_postfx.json` 即可生成，输出双路结果：`10yrs/raw_cel`（纯净底图）与 `10yrs/graded_mv`（胶片后期成品）。