# 门捷列夫传记漫画 - 完成报告

- **项目**: 门捷列夫传记知识漫画
- **风格**: Ink-wash Manga（水墨漫画风）
- **基调**: 沉稳 (Calm/Rational)
- **布局**: 标准 (Standard)
- **纵横比**: 16:9 widescreen (landscape)
- **共 14 页**: 封面 + 12 页正文 + 封底

## 文件结构

```
comic/mendeleev-biography/
├── source-mendeleev.md              # 源资料（生平事迹）
├── analysis.md                      # 内容分析
├── storyboard.md                    # 故事板（6幕14页）
├── characters/
│   └── characters.md                # 角色定义（6个角色）
├── prompts/
│   ├── 00-cover-mendeleev.md        # 封面提示词
│   ├── 01-page1-tobolsk-snow.md     # P1 托博尔斯克的雪
│   ├── 02-page2-mothers-glass-factory.md  # P2 母亲的玻璃厂
│   ├── 03-page3-saint-petersburg-steps.md # P3 圣彼得堡的阶梯
│   ├── 04-page4-heidelberg-laboratory.md  # P4 海德堡的实验室
│   ├── 05-page5-element-card-ocean.md    # P5 元素卡片的海洋
│   ├── 06-page6-periodic-law-birth.md    # P6 周期律诞生
│   ├── 07-page7-prophets-courage.md      # P7 预言家的勇气
│   ├── 08-page8-elements-fulfilled.md    # P8 元素的应验
│   ├── 09-page9-multiple-identities.md   # P9 多重身份
│   ├── 10-page10-torch-of-education.md   # P10 教育的火炬
│   ├── 11-page11-from-63-to-118.md       # P11 从63到118
│   ├── 12-page12-element-101.md          # P12 第101号元素
│   └── 13-back-cover-mendeleev.md        # 封底
├── report.md                        # 本报告
```

## 六幕剧情结构

| 幕 | 页码 | 内容 |
|----|------|------|
| 第1幕：西伯利亚的童年 | P1-P2 | 托博尔斯克的雪、母亲的玻璃厂 |
| 第2幕：求学之路 | P3-P4 | 圣彼得堡的阶梯、海德堡的实验室 |
| 第3幕：顿悟时刻 | P5-P6 | 元素卡片的海洋、周期律诞生 |
| 第4幕：预测与证实 | P7-P8 | 预言家的勇气、元素的应验 |
| 第5幕：不止于化学 | P9-P10 | 多重身份、教育的火炬 |
| 第6幕：遗产与永恒 | P11-P13 | 从63到118、第101号元素、封底 |

## 未完成项

- 角色表 characters/characters.png — 需要 image_generate（需配置 FAL_KEY）
- 全部 14 张图像 — 同上（FAL.ai key 缺失）
- 图像生成命令：`image_generate(prompt=提示词内容, aspect_ratio="landscape")` + `curl -o` 下载

## 图像生成参数

使用 `image_generate` 工具，参数：
- `prompt`: 各提示词文件的场景描述（已写入 prompts/ 下）
- `aspect_ratio`: `"landscape"` (16:9)
- 下载路径模板: `/root/comic/mendeleev-biography/NN-pageX-mendeleev.png`
- 角色表: `characters/characters.png`

## 重新生成指令

```bash
# 1. 配置 FAL_KEY
hermes config set image_gen.model fal-ai/flux-2/klein/9b
export FAL_KEY="xxx"

# 2. 对每个 prompts/NN-*.md 调用 image_generate(prompt=file_content, aspect_ratio="landscape")
# 3. curl -fsSL "<url>" -o "/root/comic/mendeleev-biography/NN-<page>.png"
```