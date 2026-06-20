# 生图提示词模板

每张图单独生成。根据内容替换变量，不要把多张图拼在一起。

## 文章配图 / 知识科普模板

```text
Generate one standalone 16:9 horizontal illustration on pure white background.

Visual DNA:
Pure white background. Minimalist black hand-drawn line art. Slightly wobbly pen lines. Lots of empty white space. Sparse amber-gold/red/blue handwritten annotations (Chinese-English mixed). Clean absurd product-sketch feeling. No gradients, no shadows, no paper texture, no complex background, no commercial vector style, no PPT infographic look, no cute mascot poster, no children's illustration.

Recurring IP character required:
宝, a whiskey bottle character with amber liquid body, cork cap, white label with "宝" in calligraphy style, two white dot eyes above the label, thin black stick arms and legs, blank deadpan expression. 宝 must perform the core conceptual action, not decorate the scene. Make it serious, slightly bizarre, not cute, no exaggerated emoji expressions (no starry eyes, hearts, drool).

Theme:
{威士忌知识主题 / 品牌产品主题}

Structure type:
{Workflow 流程 / 系统局部 / 前后对比 / 角色状态 / 概念隐喻 / 方法分层 / 地图路线 / 小漫画分镜 / 风味轮 / 陈年时间线 / 产区地图 / 并排品鉴对比 / 风味变化曲线}

Core idea:
{这张图要表达的核心意思}

Composition:
{具体画面：宝在哪里、正在做什么、主要物件是什么、信息如何流动}

Suggested elements:
{元素1} / {元素2} / {元素3}（从威士忌物件池选：橡木桶、蒸馏壶、格兰杯等）

Chinese handwritten labels:
{标注词1} / {标注词2} / {标注词3}
标注语言规则：专有名词保留英文原词（Speyside / Islay / Sherry cask / Peat / Single Malt 等），普通描述用中文。英文占比不超过整张图标注的 40%。

Color use:
Black for main line art and 宝. Amber-gold for main flow path/arrows/liquid. Red only for key highlights/flavor peaks/warnings. Blue for secondary notes/temperature/tasting notes. Dark grey for peat/smoke areas.

Constraints:
One image explains only one core structure. Keep the main subject around 35%-55% of the canvas (leave more space for subtitles if used as video illustration). Preserve at least 35% blank white space. Use at most 5-8 short mixed-language labels. Do not write a title in the top-left corner. Do not make it a formal diagram or course slide. Invent a fresh visual metaphor for this specific topic. It should be clear but not instructional, interesting but not childish, strange but clean.
```

## 视频内文插图模板

和上面模板相同，额外注意：

```text
Video illustration variant:
- Increase label font size by ~20% compared to article version.
- Position main subject slightly higher to leave bottom space for subtitle overlay.
- Reduce element density: fewer objects, larger spacing between elements.
- Labels should remain legible at small video thumbnail size.
- Avoid placing critical information in the bottom 15% of the image (subtitle zone).
```

## 图像编辑提示

去掉左上角标题：

```text
Edit the provided image. Remove only the handwritten title "{要删除的文字}" and its underline from the top-left corner. Fill that area with the same clean white background, matching the surrounding blank paper. Preserve everything else exactly: characters, labels, paths, line style, composition, aspect ratio, and image quality. Do not add any new text or objects.
```

增强宝的参与感：

```text
Regenerate this illustration with the same core meaning and layout, but make 宝 more central to the conceptual action. 宝 should be doing the work that explains the idea — operating equipment, tasting, pointing, building — not standing beside the diagram. Keep it clean, sparse, hand-drawn, and not cute.
```
