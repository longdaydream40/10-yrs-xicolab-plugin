# 《10 yrs.》画风拆解与 Krea 2 Turbo 本地 ComfyUI 工作流指南

> **目标**：在本地 **ComfyUI + Krea 2 Turbo**（8 步蒸馏模型，暂不训练专属 LoRA）环境中，通过 **`nkxx188/ComfyUI-Krea2-StyleTransfer`** 注意力层注入与 **ComfyUI 内置胶片后期节点**，稳定复现参考图中的**独立动画短片 / 日系 MV 哑光赛璐璐画风**。

---

## 一、画风四层视觉拆解（Style DNA）

这三张参考图虽然处于两种截然不同的光线与配色场次（雪地平光 vs 落日强撞色），但底层共享完全一致的**4 层视觉规则**：

| 维度 | 核心特征 | 实测指标 / 视觉锚点 | 对 Krea 2 工作流的约束意义 |
|---|---|---|---|
| **1. 线稿语言<br>Lineart** | 炭黑偏暖微手绘细线；简洁排线与局部微断褶皱 | 暗部最深 1% 均值 `#12080b`~`#13090b`（Mood A）或 `#040723`（Mood B），**非 `#000000` 死黑**；毛线帽/围巾用平行短竖线，大衣袖褶带少量原画感细线 | 需要注意力层 `ref_k_strength` 注入线条笔触，不能只靠文本词 |
| **2. 着色模式<br>Matte Cel** | 严格双色扁平赛璐璐（Base + 硬边 Shadow），**彻底去高光** | 头发无高光环、衣物无油亮渐变；体积感仅靠硬边阴影块或薄轮廓切光（Mood B 皮肤/衣领有珊瑚粉 Rim Light） | **关键难点**：Krea 2 Turbo 默认偏写实/柔光，必须靠媒介词前置 + `StyleTransfer` 强压渐变 |
| **3. 前后景分离<br>Depth & Backdrop** | 锐利前景人物 + 无描线大虚化氛围背景 | 三张图背景均无轮廓线，雪山/粉坡呈现强浅景深散景（`bokeh`）；平均饱和度 Mood A 约 `0.15~0.16`，Mood B 跃升至 `0.62` | 分镜阶段可按景别决定是否加深度模糊；当前以 Prompt + Style Ref 锁住“无描线背景”优先 |
| **4. MV 胶片后期<br>Film Post-FX** | 黑位抬高 + 亮边微光晕 + 极轻柔焦/颗粒 | 亮部白点克制（图 1 最高 1% 仅 `#eaeeef`、图 3 `#f3c4b5`），暗部抬高不死黑，高对比交界有轻微 Halation | **拆出为独立 ComfyUI 后期节点**，同时保留干净的 `raw_cel` 底图供后续 I2V 使用 |

### 实测标准色板（从 3 张参考图采样）

- **Mood A — 柔和低饱和日常/雪景（参考图 1 & 图 2）**
  - 黑位 / 深外套：`#12080b` ~ `#1a1619`（暖紫炭黑）
  - 浅米毛线帽：`#c59b95`（灰粉卡其）
  - 淡紫银发色：`#b8a0ae` ~ `#b99ead`
  - 哑光肤色：`#dda79b` / 阴影 `#bb8b84`
  - 远景雾紫山脊：`#655476` ~ `#8a759b`
  - 雪地高光上限：`#e6ecec` ~ `#e8faee`
- **Mood B — 强冷暖撞色 / 落日轮廓光（参考图 3）**
  - 深蓝夜空：`#26549e`
  - 夕阳品红斜坡：`#d73a59` ~ `#da445f`
  - 暗部靛紫黑：`#040e31` ~ `#1b112d`
  - 暮紫发色亮/暗：`#5b365d` / `#1d2046`
  - 暖桃白外衣 & 轮廓光边：`#f2c3b3` / `#f1c1b4`

---

## 二、去水印标准参考图清单

原始参考图 2 与图 3 右下角含有平台水印，若直接送入 `Krea2StyleReference` 会导致注意力键值把文字/图标特征泄露到生成图底部。仓库内已提供无损去水印裁剪（保留精确 `16:9` 构图与原始像素特征）的干净参考图：

- [ref_01_moodA_closeup_1x1.png](../style_refs/ref_01_moodA_closeup_1x1.png)（`1024x1024`）—— Mood A 特写：适合参考手部、毛线帽/围巾排线与柔和侧脸线稿。
- [ref_02_moodA_snow_16x9.png](../style_refs/ref_02_moodA_snow_16x9.png)（`832x468`，16:9）—— Mood A 宽画幅主力参考：柔和雪景漫反射、极简哑光赛璐璐。
- [ref_03_moodB_sunset_16x9.png](../style_refs/ref_03_moodB_sunset_16x9.png)（`832x468`，16:9）—— Mood B 宽画幅主力参考：强烈冷暖撞色、夕阳暖粉轮廓光与原画褶皱线。

> 使用前若在 **XIcolab** 中通过 [`xicolab-plugin.json`](../xicolab-plugin.json) 一键导入，参考图会自动同步至 `input/10-yrs-matte-cel/`（工作流已预填该相对路径）；若在纯本地 ComfyUI 手动使用，请将 `style_refs/` 下的三张 PNG 复制到 `ComfyUI/input/10-yrs-matte-cel/`（或在 `LoadImage` 重新选择图片）。

---

## 三、Krea 2 Turbo 机制陷阱与 Prompt 写法

### 1. 为什么不能依赖 Negative Prompt？
Krea 2 Turbo（8 步蒸馏版）标准推理使用 **`CFG = 1.0`**，工作流中负向条件走 `ConditioningZeroOut`。在 `CFG = 1.0` 下，**负向提示词会被完全旁路**（写 `3d, glossy, photorealistic` 不会生效）。

**正确对策：**
1. **首句强声明 2D 动画静帧媒介**（Krea 2 的 Qwen3-VL 文本编码器对开头的媒介锚定极为敏感）。
2. **把避坑要求写成正向约束词**（例如 `flat two-tone matte cel shading with zero glossy hair highlights and zero 3D gradients`、`zero background lineart`）。
3. **注意力层压制写实材质**：由 `Krea2StyleTransfer` 负责锁定笔触与哑光色块。

### 2. 四段式通用 Prompt 骨架

```text
[1. 媒介与画幅] A 2D indie anime short film cel animation frame, <景别> in 16:9 widescreen.
[2. 主体与动作] <角色外貌、发型、服饰、表情、动作与镜头朝向>.
[3. 线稿与赛璐璐锁] Drawn with clean thin dark charcoal ink outlines, subtle hand-drawn crease ticks, flat two-tone matte cel shading with zero glossy hair highlights and zero 3D gradients.
[4. 场景、光影与纯净约束] Background is <场景描述> with heavy shallow depth-of-field bokeh and zero background lineart. <光影色调描述>, cinematic anime MV still, pure imagery with no text or watermark.
```

### 3. 双场次 Prompt 预设

#### 预设 A：柔和日常 / 漫反射平光（配合 `ref_02_moodA_snow_16x9.png`）
```text
A 2D indie anime short film cel animation frame, medium close-up shot in 16:9 widescreen. A young girl with pale lavender-silver windswept hair wearing a beige knit pom-pom beanie, matching ribbed scarf, and matte charcoal oversized coat, gentle happy smile, looking aside. Drawn with clean thin dark charcoal-brown ink outlines, subtle hand-drawn crease ticks, flat two-tone matte cel shading with zero glossy hair highlights and zero 3D gradients. Background is an out-of-focus snowfield and muted purple-grey mountain ridge with heavy shallow depth-of-field lens blur and zero background lineart. Muted cozy colors, soft diffuse overcast daylight, cinematic anime MV still, pure imagery with no text or watermark.
```

#### 预设 B：情绪高潮 / 强冷暖与夕阳轮廓光（配合 `ref_03_moodB_sunset_16x9.png`）
```text
A 2D indie anime short film cel animation frame, medium shot in 16:9 widescreen. A girl with short wavy dark indigo hair wearing thin round gold glasses and a dark navy scarf over a cream coat, looking back over her shoulder at dusk. Drawn with clean thin dark charcoal ink outlines, subtle hand-drawn fabric fold lines, flat two-tone matte cel shading with crisp sunset peach rim-light edge and zero glossy hair highlights. Background is a heavily blurred deep cobalt sky and vibrant coral-pink hillside with extreme shallow depth-of-field bokeh and zero background lineart. High-contrast warm-cool palette, cinematic anime MV frame, pure imagery with no text or watermark.
```

> **跨场景迁移防内容泄露技巧**：如果你想画**新场景**（例如“黄昏地铁站台 / 夜晚便利店门口”）但保留参考图的画风，先用上方的 `[4. 场景]` 替换成目标场景（保持 `with shallow depth-of-field blur and zero background lineart`），若发现参考图的雪地或红坡依然渗入背景，按第四节将 `Krea2StyleTransfer` 切到 `custom` 适当调低 `value_adain_strength`（`0.65 -> 0.40`）。

---

## 四、ComfyUI 工作流落地与调参手册

### 1. 环境前置准备

- **必备自定义节点**：安装 [`nkxx188/ComfyUI-Krea2-StyleTransfer`](https://github.com/nkxx188/ComfyUI-Krea2-StyleTransfer) 到 `ComfyUI/custom_nodes/ComfyUI-Krea2-StyleTransfer` 并重启 ComfyUI。
- **必备本地模型权重**（参照 Comfy-Org Krea-2 标准路径）：
  - `ComfyUI/models/diffusion_models/krea2_turbo_fp8_scaled.safetensors`（若你本地是 `krea2_turbo_fp8.safetensors` 或 GGUF/BF16，导入后在 `UNETLoader` 下拉框替换即可）
  - `ComfyUI/models/text_encoders/qwen3vl_4b_fp8_scaled.safetensors`（`CLIPLoader` 类型选 `krea2`）
  - `ComfyUI/models/vae/qwen_image_vae.safetensors`

### 2. 工作流模板（可直接拖入 ComfyUI 画布）

| 工作流文件 | 适用场景 | 核心链路 |
|---|---|---|
| [krea2_10yrs_single_ref_postfx.json](../workflows/krea2_10yrs_single_ref_postfx.json) | **日常主力**：按场次在 Mood A / Mood B 之间切换参考图 | `Krea2StyleReference` → `Krea2StyleTransfer` → `KSampler(8步)` → 双路输出（干净底图 + 胶片后期） |
| [krea2_10yrs_dual_ref_postfx.json](../workflows/krea2_10yrs_dual_ref_postfx.json) | **混融实验**：例如用图 2 锁极简线条，借用图 3 的夕阳轮廓光氛围 | `Krea2TwoStyleReferences` → `Krea2TwoStyleTransfer`（`primary_reference=1`, `first_phase_ratio=0.75`）→ 双路输出 |

### 3. 核心采样与风格注入参数

- **采样器（`KSampler`）**：
  - `steps`: `8`
  - `cfg`: `1.0`
  - `sampler_name`: `euler_ancestral`（`ComfyUI-Krea2-StyleTransfer` 实测推荐；也可对比官方 `euler`）
  - `scheduler`: `simple`
  - `denoise`: `1.0`
- **分辨率（`Krea2SizePreset`）**：
  - 跑测试/抽种子：`0.5K` + `16:9`（`768x448`）
  - 正式分镜关键帧：`1K` + `16:9`（`1360x768`）或 `1.5K` + `16:9`（`2048x1152`）
- **`Krea2StyleTransfer` 关键调参（默认先用 `mode = recommended`，需要微调时切 `custom`）**：
  - **`low_scale_end`（默认 `1.10`）**：压制参考图构图/物体泄露的关键阈值，保持较低值防内容泄露。
  - **`ref_k_strength`（默认 `1.06`）**：在不抬高内容泄露的前提下，独立拉回线条粗细与赛璐璐材质感。觉得不够扁平/线太弱时可试探 `1.08 ~ 1.15`。
  - **`value_adain_strength`（默认 `0.65`）**：控制参考图色彩/明暗统计向目标画面的迁移强度。**新场景总被雪白或品红染色时，降到 `0.35 ~ 0.50`**。
  - **双图模式 `first_phase_ratio`（默认 `0.75`，建议区间 `0.70 ~ 0.80`）**：决定第一阶段主参考图占多少采样比重，保证 `primary_reference = "1"` 先定好线条和哑光骨架，后期阶段再混入图 2 的色调。

### 4. 独立胶片后期层（100% 内置节点，零额外插件）

工作流从 `VAEDecode` 分出两路保存，兼顾**下游制作灵活性**与**成片感**：

1. **`Save Clean Cel Base (Raw)` → `10yrs/raw_cel`**
   - 保留未经光晕/颗粒污染的纯平涂赛璐璐底图，最适合后续喂给 **I2V 图生视频**、**抠像/分层** 或 **`Unlimited-SVG` 矢量化**。
2. **`Save Graded MV Frame` → `10yrs/graded_mv`**（串联 4 个 ComfyUI 内置节点）：
   - **边缘微光晕（Halation）**：`ImageBlur(blur_radius=12, sigma=4.5)` → `ImageBlend(blend_mode="screen", blend_factor=0.14)`
   - **黑位抬高（Lifted Black Floor）**：`EmptyImage` → `ImageBlend(blend_mode="screen", blend_factor=0.65)`
     - **Mood A 默认色值**：`1773594`（十六进制 `0x1b101a`，Screen 0.65 后纯黑精确抬升至 `~#120a11`，贴合参考图 1/2 的暖紫暗部）
     - **Mood B 建议色值**：将 `EmptyImage` 的 `color` 改为 `527404`（`0x080c2c`）且 `blend_factor` 调为 `0.35`，即可复现参考图 3 的冷靛青暗部
   - **极轻胶片颗粒**：`ImageAddNoise(strength=0.015)`

---

## 五、后续短片管线扩展建议（预留升级位）

1. **何时升级到专属 Style LoRA**：如果进入正式批量分镜后，遇到大幅度动作/远景镜头在免训练 `StyleTransfer` 下仍有轻微画风漂移，可按官方 **“Train on RAW, Run on Turbo”** 路线：收集 15~30 张同画风干净静帧，在 `Krea 2 RAW` 上用 `ai-toolkit` / `musubi-tuner` 训练 Style LoRA，再在现有工作流 `UNETLoader` 后串一个 `LoraLoaderModelOnly`，把 `Krea2StyleTransfer` 留给每场戏的色彩/光影情绪参考。
2. **分镜景别虚化扩展**：目前为保证画风锁死先不强加抠像模糊；后期做近景/特写若希望比模型直出更稳的景深分离，可在 `VAEDecode` 后插入 Depth 节点生成景深蒙版，仅对远景层做 `ImageBlur`。
