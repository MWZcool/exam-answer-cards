# exam-answer-cards

一个给 DeepSeek Harness（DSH）用的 Agent Skill：把数学、物理题做成**高考评分点风格的答案卡**，必要时配内联 SVG 图和原题物理动画，并完成 HTML → PDF → 逐页目检的交付流程。

> 这不是“代写作业”的提示词合集，而是一份能落地检查的流程规范：先独立解题，再按得分点排版，最后真的打开成品检查图、公式、正负号和末态。

## 流程

1. **读题**：旋转、裁剪题目照片，逐字抄全题干、选项、小问和单位；保留原图，区分黑色原答与红色订正。照片不清就明说，不编。
2. **独立求解**：先算清楚再对照卷面；物理先定正方向，区分速度与速率，核对每个阶段的初末状态和题目给的总时间。
3. **答案卡**：固定包含完整原题 → 按评分点拆步的解答 → 答案汇总；有手写痕迹时再加思路与错因点评。
4. **配图**：默认内联 SVG，白底黑线、虚线辅助线、实心箭头；每题最多两张新增说明图，原题图必须保留。
5. **物理原题动画**：运动、受力变化、电路、光路、磁场、波动、实验过程优先轻动画；物体画成小方块或原轮廓，重复运动要演后续周期，题目给总时长就演到那个时刻，末态位置与带符号速度按真实时刻算。
6. **渲染校验**：离线 KaTeX 预渲染、内联字体与 CSS；Edge 无头转 PDF；逐页栅格化目检图是否跨页、标签是否压线、公式是否溢出；动画检查关键帧、控件和末态。
7. **交付**：能转 PDF 的默认交付 PDF 并保留 HTML 源文件；只要动画的请求只交动画 HTML。

## 预览

![答案卡第一页：完整原题、原图及受力分析](docs/preview-answer-card.png)

![传送带动画 t=60.0s 末态](docs/preview-animation.png)

## 示例

[`examples/physics-q15/`](examples/physics-q15/) 是一道水平与倾斜组合传送带题：

- [答案卡 PDF](examples/physics-q15/answer-card.pdf)（4 页）
- [答案卡 HTML](examples/physics-q15/answer-card.html)（约 1 MB，自包含 KaTeX 字体与内联 SVG）
- [传送带动画 HTML](examples/physics-q15/conveyor-animation.html)（0–60 s，小方块工件，带符号速度、重复周期、进度条与打印关键帧）

## 安装为 DSH 技能

要求：可用的 DeepSeek Harness，且技能目录为默认的 `~/.dsh/skills`（Windows 下是 `%USERPROFILE%\.dsh\skills`）。

先克隆仓库：

```powershell
git clone https://github.com/MWZcool/exam-answer-cards.git
```

**Windows PowerShell**

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.dsh\skills" | Out-Null
Copy-Item -Recurse -Force ".\exam-answer-cards\skills\exam-answer-cards" "$env:USERPROFILE\.dsh\skills\"
```

**macOS / Linux**

```bash
mkdir -p ~/.dsh/skills
cp -R exam-answer-cards/skills/exam-answer-cards ~/.dsh/skills/
```

回到 DSH 新开一个会话，让技能目录刷新；然后在消息里加载 `exam-answer-cards`，或者直接描述任务（例如“用 exam-answer-cards 把这道题做成答案卡并配图”）。

## 示例提示

```text
用 exam-answer-cards 处理这张照片里的第 15 题：
1. 先完整抄题并给出独立解答；
2. 做成高考评分点格式的答案卡，保留原图并配受力/运动图；
3. 转成 PDF，逐页检查有没有图被截断、标签压线。
```

只想要动画时直接说：

```text
只做原题动画，不要解题过程，也不要 PDF。用 exam-answer-cards。
```

## 适用范围

- 适合高中数学、物理解答题、选择题、实验题和带图题的答案卡；生物、化学等需要配图的题目可复用版式与 QA 流程，但示例目前只有高中物理。
- 当前 PDF 转换与逐页目检说明按 **Windows + Edge + PowerShell** 写；其他系统需换成对应的浏览器与 PDF 栅格化工具。
- 技能要求 agent 真正校验公式、正负号、末态和输出文件；它不能替代用户对原题来源、评分标准与最终结果的复核。
- 公开仓库里的示例由用户提供的错题脱敏整理；原题版权归原出处所有。发布新示例前请先去掉姓名、学校、考号等个人信息。

## 路线图

- [x] 把完整工作流整理成 DSH 技能
- [x] 公开第一版与可运行示例
- [ ] 按 DSH bundle 规范补 `package.json`、locale、图标、详情页，做成可安装插件
- [ ] 抽出跨平台的离线 KaTeX 渲染、PDF 栅格化与动画关键帧检查脚本
- [ ] 增加数学几何、电路与光路示例

## 许可

[MIT](LICENSE)
