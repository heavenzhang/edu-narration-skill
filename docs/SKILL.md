# 交互式教育可视化讲解系统 — 通用 Skill

> **来源**：提炼自开源项目 [mathviz](https://github.com/zhangifonly/mathviz)（数学之美 - 交互式数学可视化实验平台）
> **适用领域**：任何需要"可视化 + 语音讲解 + 动画同步"的教育内容（数学、物理、化学、生物、计算机科学、金融、工程等）
> **核心理念**：Khan Academy 风格 —— 每一句口播都对应一个精确的可视化场景状态，音频与动画逐句同步

---

## 一、Skill 概述

### 1.1 这个 Skill 解决什么问题

在教育可视化平台中，常见痛点是：
- 学生面对复杂的交互式界面，不知道该看什么、该操作什么
- 纯文字说明难以解释动态过程（如波形变化、几何变换）
- 视频录制成本高、不可交互、更新困难

本 Skill 定义了一套**"逐句讲解 + 场景同步"**的标准方法论：
1. 将知识点拆解为口播稿件（每句 15-40 字）
2. 为每句口播配置一个精确的可视化场景状态
3. 用 TTS 生成语音音频
4. 播放时音频与动画逐句同步，暂停时可交互探索

### 1.2 适用场景

| 场景 | 示例 |
|------|------|
| 数学概念可视化 | 傅里叶变换、微积分、线性代数、概率统计 |
| 物理过程模拟 | 波动方程、热传导、三体运动、混沌系统 |
| 化学反应动画 | 分子结构、反应过程、晶体生长 |
| 计算机科学演示 | 算法可视化、数据结构、密码学原理 |
| 金融模型讲解 | 回归分析、优化算法、贝叶斯推断 |
| 任何"讲解 + 动画"的教育内容 | 只要有可视化和语音同步需求 |

### 1.3 核心价值

- **可复用**：一次编写稿件和场景配置，自动生成音频和动画
- **可交互**：暂停讲解后用户可自由探索参数
- **多语言/多声音**：支持多种 TTS 语音角色切换
- **可质检**：标准化质检脚本确保内容一致性
- **低成本**：文本稿件 + TTS 替代视频录制，更新只需改文本

---

## 二、系统架构

### 2.1 整体架构图

```
┌─────────────────────────────────────────────────────────────┐
│                    讲解系统架构                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐   │
│  │  口播稿件     │───▶│  场景配置     │───▶│  场景组件    │   │
│  │  (Script)    │    │  (Scenes)    │    │  (Renderer)  │   │
│  └──────┬───────┘    └──────────────┘    └──────┬───────┘   │
│         │                                       │           │
│         ▼                                       ▼           │
│  ┌──────────────┐                      ┌──────────────┐    │
│  │  音频生成     │                      │  演示器      │    │
│  │  (TTS)       │─────────────────────▶│  (Presenter) │    │
│  └──────────────┘                      └──────┬───────┘    │
│                                                │            │
│                                                ▼            │
│                                        ┌──────────────┐    │
│                                        │  质检系统    │    │
│                                        │  (QA)        │    │
│                                        └──────────────┘    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 核心组件

| 组件 | 职责 | 技术选型建议 |
|------|------|-------------|
| **口播稿件 (Script)** | 定义讲解文本、段落结构、动画触发 | TypeScript / JSON |
| **场景配置 (Scenes)** | 将每句口播映射到可视化状态 | TypeScript 配置数组 |
| **场景渲染器 (Renderer)** | 根据场景状态渲染可视化内容 | React / Vue / 任意前端框架 |
| **演示器 (Presenter)** | 全屏 PPT 式界面，播放/暂停/导航 | React 组件 |
| **状态管理 (Context)** | 全局播放状态、语音切换、进度跟踪 | React Context / 状态管理库 |
| **音频生成 (TTS)** | 将文本转为语音 MP3 文件 | Edge TTS / Azure TTS / 任意 TTS |
| **质检系统 (QA)** | 验证稿件/场景/音频的一致性 | Python 脚本 |

### 2.3 数据流

```
编写稿件 ──▶ 导出 JSON ──▶ TTS 生成音频 ──▶ 创建场景配置
                                              │
                                              ▼
用户点击"开始讲解" ──▶ 加载稿件 + 音频清单 ──▶ 播放第 1 句
                                              │
                                    ┌─────────┴─────────┐
                                    ▼                     ▼
                              渲染对应场景           播放对应音频
                                    │                     │
                                    └─────────┬───────────┘
                                              ▼
                                    音频结束 ──▶ 自动播放下一句
                                    用户暂停 ──▶ 可交互探索
```

---

## 三、标准化制作流程（六步法）

### 第一步：编写口播稿件

**文件**：`src/narrations/scripts/{course-id}.ts`

```typescript
import type { NarrationScript } from '../types'

export const {courseId}Narration: NarrationScript = {
  id: '{course-id}',                    // 唯一标识
  title: '课程标题',
  subtitle: '副标题',
  difficulty: 'beginner' | 'intermediate' | 'advanced',  // 难度等级
  targetAge: '目标受众描述',
  voice: 'xiaoxiao' | 'yunxi',         // 默认语音（女声/男声）

  meta: {
    author: '作者',
    version: '1.0.0',
    createdAt: 'YYYY-MM-DD',
    updatedAt: 'YYYY-MM-DD',
  },

  objectives: [                         // 学习目标
    '学习目标 1',
    '学习目标 2',
  ],

  prerequisites: [                      // 前置知识
    '前置知识 1',
  ],

  sections: [
    {
      id: 'intro',                      // 段落 ID（必须与 scene 配置一致）
      type: 'intro',                    // 段落类型
      title: '开场引入',
      lines: [
        {
          id: 'intro-1',                // 行 ID（格式：段落ID-序号）
          text: '第一句讲解文本...',     // 15-40 字
          animation: {                  // 可选：动画触发
            action: 'reset',
            params: {},
            delay: 0,
          }
        },
        // 更多行...
      ]
    },
    // 更多段落...
  ],

  furtherReading: [                     // 延伸阅读
    { title: '相关主题', description: '描述', link: '/path' }
  ],
}
```

#### 段落结构规范

每个课程应包含以下标准段落（可按需调整）：

| 段落 ID | 段落名称 | 内容要求 | 建议行数 |
|---------|----------|----------|----------|
| `intro` | 开场引入 | 欢迎语、课程简介、学习目标 | 3-5 行 |
| `concept` | 核心概念 | 原理、核心思想解释 | 3-5 行 |
| `formula` | 公式/规则 | 数学公式、符号含义、规则说明 | 3-4 行 |
| `parameters` | 参数说明 | 各参数的作用和影响 | 3-5 行 |
| `animation` | 动画演示 | 引导用户观察动画效果 | 4-6 行 |
| `application` | 实际应用 | 现实世界的应用场景 | 4-5 行 |
| `summary` | 总结回顾 | 知识点总结、鼓励探索 | 4-6 行 |

#### 文本编写要求

1. **语言风格**：口语化表达，语气亲切自然，像老师在讲课
2. **句子长度**：每句 15-40 字，一个概念一句话
3. **专业术语**：首次出现时给出解释，中英文术语并用
4. **节奏控制**：重要概念后适当分句停顿，动画演示时给观察时间
5. **年龄适配**：
   - 入门级（6-12 岁）：用生活化比喻，避免术语
   - 基础级（12-15 岁）：引入术语但配解释
   - 高级（15-18 岁）：可直接使用专业术语
   - 专业级（大学+）：严谨学术风格

---

### 第二步：设计场景配置（核心步骤）

**文件**：`src/components/NarrationPresenter/{courseId}Scenes.ts`

**核心原则：每一行口播必须有对应的 `lineState` 配置，确保动画与口播内容完全同步。**

```typescript
import type { NarrationLineScene, SceneState } from './types'

// 默认场景状态
export const default{CourseId}State: SceneState = {
  // 课程专属状态字段
  // 例如：waveType, frequency, amplitude, terms, isAnimating...
}

// 场景配置数组
export const {courseId}Scenes: NarrationLineScene[] = [
  {
    lineId: 'intro-1',           // ⚠️ 必须与稿件中的 line.id 一一对应
    sectionId: 'intro',           // ⚠️ 必须与稿件中的 section.id 一致
    scene: {
      id: 'intro-welcome',       // 场景唯一 ID
      type: 'title',              // 场景类型
      initialState: {},           // 可选：覆盖默认状态
      interactive: {},            // 可选：交互配置
    },
    // ⚠️ 必须配置 lineState，控制此行播放时的精确可视化状态
    lineState: {
      params: { /* 动画参数，必须与口播内容匹配 */ },
      show: { group1: false, formula: false },  // 控制显示哪些元素
      highlight: ['elementId'],                   // 高亮哪些元素
      annotation: { text: '标注文字', position: 'bottom' },  // 屏幕标注
      animate: { type: 'fadeIn', duration: 300 }, // 动画效果
    }
  },
  // 更多场景...
]
```

#### lineState 配置说明

| 字段 | 类型 | 说明 | 重要性 |
|------|------|------|--------|
| `params` | `Record<string, unknown>` | 动画参数，**必须与口播内容一致** | ⚠️ 必填 |
| `show` | `Record<string, boolean\|number>` | 控制显示哪些元素 | 推荐 |
| `highlight` | `string[]` | 高亮的元素 ID 列表 | 可选 |
| `annotation` | `{ text, position }` | 屏幕标注文字 | 可选 |
| `animate` | `{ type, duration }` | 动画效果 | 可选 |

#### 场景类型

| 类型 | 说明 | 用途 |
|------|------|------|
| `title` | 标题场景 | 开场、总结 |
| `text` | 纯文字说明 | 概念解释 |
| `animation` | 动画演示 | 配合讲解播放动画 |
| `interactive` | 交互场景 | 暂停时可操作 |
| `formula` | 公式展示 | 数学公式/规则讲解 |
| `comparison` | 对比展示 | 并排对比两种视图 |
| `illustration` | 插图场景 | 形象化示例图片 |
| `application` | 应用场景 | 实际应用案例 |
| `summary` | 总结场景 | 知识点回顾 |

#### 关键约束

1. **行数对齐**：场景配置数组长度 = 口播稿件总行数
2. **ID 对齐**：每个 `lineId` 和 `sectionId` 必须与稿件完全匹配
3. **参数对齐**：`lineState.params` 中的数值必须与口播文本中的数值一致
   - 口播说"3 乘以 4" → `params: { num1: 3, num2: 4 }`
   - 口播说"调到 50" → `params: { terms: 50 }`

---

### 第三步：创建场景渲染组件

**目录**：`src/components/NarrationPresenter/scenes/{CourseId}/`

每个课程创建专属场景渲染器，复用实验页面的可视化逻辑：

```typescript
// scenes/{CourseId}/index.ts
export { default as {CourseId}TitleScene } from './{CourseId}TitleScene'
export { default as {CourseId}DemoScene } from './{CourseId}DemoScene'

// scenes/{CourseId}/{CourseId}SceneRenderer.tsx
interface Props {
  scene: NarrationLineScene | null    // 当前场景配置
  isInteractive: boolean              // 是否可交互（暂停时为 true）
}

export default function {CourseId}SceneRenderer({ scene, isInteractive }: Props) {
  const { scene: sceneConfig, lineState } = scene || {}

  // 根据 sceneConfig.type 渲染不同的可视化内容
  // 优先使用 lineState.params 中的参数
  // 复用实验页面的可视化组件

  if (!sceneConfig) return <LoadingPlaceholder />

  switch (sceneConfig.type) {
    case 'title':
      return <TitleScene />
    case 'animation':
    case 'interactive':
      return <DemoScene
        params={lineState?.params}
        show={lineState?.show}
        isInteractive={isInteractive}
      />
    case 'formula':
      return <FormulaScene formula={lineState?.params?.formula} />
    // ...
  }
}
```

#### 渲染器设计原则

1. **复用优先**：场景渲染器应复用实验页面的可视化组件，避免重复代码
2. **参数驱动**：所有可视化状态由 `lineState.params` 驱动，确保与口播同步
3. **渐进显示**：使用 `lineState.show` 控制元素的渐进出现
4. **交互隔离**：仅在 `isInteractive` 为 true 时允许用户操作

---

### 第四步：注册场景渲染器

#### 4.1 在演示器中注册场景配置

```typescript
// NarrationPresenter.tsx

// 场景配置映射表
const sceneConfigMap: Record<string, {
  scenes: NarrationLineScene[]
  defaultState: SceneState
}> = {
  '{course-id}': {
    scenes: {courseId}Scenes,
    defaultState: default{CourseId}State,
  },
  // ...其他课程
}
```

#### 4.2 在工厂中注册渲染器

```typescript
// scenes/SceneRendererFactory.tsx

const {CourseId}SceneRenderer = lazy(() => import('./{CourseId}/{CourseId}SceneRenderer'))

const rendererMap: Record<string, ReturnType<typeof lazy>> = {
  '{course-id}': {CourseId}SceneRenderer,
  // ...其他课程
}
```

#### 4.3 在渲染逻辑中添加分发

```typescript
// NarrationPresenter.tsx 的 renderScene 函数
const renderScene = () => {
  const scriptId = script?.id

  // 使用专属场景渲染器
  if (scriptId && experimentsWithCustomRenderer.includes(scriptId)) {
    return (
      <SceneRendererWrapper
        experimentId={scriptId}
        scene={currentScene}
        isInteractive={isInteractive}
      />
    )
  }

  // 默认场景渲染（使用通用场景组件）
  switch (scene.type) {
    case 'title': return <TitleScene />
    case 'waveform': return <WaveformScene />
    // ...
  }
}
```

---

### 第五步：生成音频

#### 5.1 导出稿件为 JSON

将 TypeScript 稿件导出为 JSON 格式，供 TTS 脚本读取：

```bash
# 导出命令（根据项目配置）
npm run export-narrations
# 或手动运行导出脚本
```

#### 5.2 生成双声音频

**⚠️ 必须生成两套音频（女声 + 男声）**

```bash
# 生成女声音频
python scripts/generate_audio.py {course-id} --voice xiaoxiao

# 生成男声音频
python scripts/generate_audio.py {course-id} --voice yunxi
```

#### 5.3 音频目录结构

```
public/audio/narrations/
└── {course-id}/
    ├── manifest.json          # 音频清单（时长、文件列表）
    ├── *.mp3                   # 默认语音音频文件
    └── yunxi/                  # 男声音频子目录
        ├── manifest.json
        └── *.mp3
```

#### 5.4 manifest.json 格式

```json
{
  "script_id": "fourier",
  "voice": "zh-CN-YunxiNeural",
  "voice_key": "yunxi",
  "files": [
    {
      "section_id": "intro",
      "line_id": "intro-1",
      "filename": "intro-intro-1.mp3",
      "path": "/audio/narrations/fourier/intro-intro-1.mp3",
      "duration": 3.52,
      "size": 56320,
      "text": "欢迎来到傅里叶变换实验。"
    }
  ],
  "total_duration": 180.5,
  "total_size": 2888000
}
```

#### 5.5 TTS 配置参数

```python
AUDIO_CONFIG = {
    'rate': '+0%',      # 语速：-50% 到 +100%
    'volume': '+0%',    # 音量：-50% 到 +50%
    'pitch': '+0Hz',    # 音调：-50Hz 到 +50Hz
}

# 语音角色映射（以 Edge TTS 为例）
VOICE_MAP = {
    'xiaoxiao': 'zh-CN-XiaoxiaoNeural',   # 女声，活泼亲切
    'yunxi': 'zh-CN-YunxiNeural',          # 男声，沉稳专业
    'yunyang': 'zh-CN-YunyangNeural',      # 男声，新闻播报风格
}
```

#### 5.6 语音选择建议

| 难度等级 | 推荐语音 | 理由 |
|----------|----------|------|
| 入门级（6-12 岁） | 女声 xiaoxiao | 活泼亲切，适合儿童 |
| 基础级（12-15 岁） | 女声 xiaoxiao | 亲切易懂 |
| 中级（15-18 岁） | 男声 yunxi | 沉稳专业 |
| 高级/专业级 | 男声 yunxi/yunyang | 学术播报风格 |

---

### 第六步：执行质检

**⚠️ 每次制作完成后必须执行质检，修复所有错误后才能提交！**

```bash
# 运行完整质检
python scripts/qa_narration.py {course-id}

# 质检通过标准：
# - 0 个错误 (❌)
# - 0 个警告 (⚠️) 或警告已确认为误报

# TypeScript 类型检查
npx tsc --noEmit

# 启动开发服务器手动测试
npm run dev
```

---

## 四、质检标准（QA Checklist）

### 4.1 文件完整性检查

| 检查项 | 通过标准 |
|--------|----------|
| 口播稿件存在 | `src/narrations/scripts/{id}.ts` 文件存在 |
| 场景配置存在 | `src/components/NarrationPresenter/{id}Scenes.ts` 文件存在 |
| 女声音频目录 | `public/audio/narrations/{id}/` 存在且有 mp3 文件 |
| 男声音频目录 | `public/audio/narrations/{id}/yunxi/` 存在且有 mp3 文件 |
| 女声 manifest | `voice_key = "xiaoxiao"` |
| 男声 manifest | `voice_key = "yunxi"` |

### 4.2 数量一致性检查

| 检查项 | 通过标准 |
|--------|----------|
| 口播行数 | 统计 script 中所有 lines = N |
| 场景配置数 | 统计 scenes 数组长度 = N |
| 女声音频数 | `ls *.mp3 \| wc -l` = N |
| 男声音频数 | `ls yunxi/*.mp3 \| wc -l` = N |
| manifest 条目 | files 数组长度 = N |

### 4.3 内容匹配检查（最重要）

对于每一行口播，逐行验证：

| 检查项 | 口播稿 | 场景配置 | 是否匹配 |
|--------|--------|----------|----------|
| lineId | `mul-2` | `lineId: 'mul-2'` | ✅ |
| sectionId | `multiplication` | `sectionId: 'multiplication'` | ✅ |
| 数值参数 | "3 乘以 4" | `params.num1: 3, params.num2: 4` | ✅ |
| 操作类型 | 乘法段落 | `params.operation: 'multiplication'` | ✅ |

**自动化检查逻辑**：

```python
# 从口播文本中提取数字
numbers_in_text = re.findall(r'\d+', line.text)

# 与 params 中的数字对比
params_numbers = [v for v in params.values() if isinstance(v, (int, float))]

# 检查是否匹配
if set(numbers_in_text) != set(str(n) for n in params_numbers):
    print(f"警告: {line.id} 数字不匹配")
```

### 4.4 音频质量检查

| 检查项 | 通过标准 |
|--------|----------|
| 文件大小 | 每个 mp3 > 10KB |
| 音频时长 | 每条 > 0.5 秒 |
| 总时长合理 | 与文本长度匹配 |

### 4.5 播放器功能检查（手动）

| 检查项 | 操作 | 预期结果 |
|--------|------|----------|
| 播放/暂停 | 点击播放按钮 | 音频播放/暂停 |
| 上一句/下一句 | 点击前进后退按钮 | 正确切换 |
| 进度条点击 | 点击进度条任意位置 | 跳转到对应位置 |
| 声音切换 | 点击女声/男声 | 立即切换为对应声音 |
| 播放速度 | 切换 0.75x/1x/1.25x/1.5x | 速度正确变化 |
| 动画同步 | 播放时观察 | 动画与口播内容一致 |
| 字幕显示 | 播放时观察 | 字幕与音频同步 |
| 暂停交互 | 暂停后操作 | 可交互探索参数 |

---

## 五、质检脚本模板

```python
#!/usr/bin/env python3
"""
讲解动画质检脚本
用法: python scripts/qa_narration.py {course-id}
"""

import sys
import os
import json
import re
from pathlib import Path

def check_narration(course_id: str):
    """执行完整质检"""
    errors = []
    warnings = []

    base_dir = Path(__file__).parent.parent / "client"

    # 1. 文件存在性检查
    print(f"\n{'='*50}")
    print(f"质检课程: {course_id}")
    print(f"{'='*50}")

    script_path = base_dir / f"src/narrations/scripts/{course_id}.ts"
    if not script_path.exists():
        errors.append(f"口播稿件不存在: {script_path}")
    else:
        print(f"✅ 口播稿件存在")

    scenes_path = base_dir / f"src/components/NarrationPresenter/{course_id}Scenes.ts"
    if not scenes_path.exists():
        scenes_path = base_dir / f"src/components/NarrationPresenter/{course_id.replace('-', '')}Scenes.ts"
    if not scenes_path.exists():
        errors.append(f"场景配置不存在")
    else:
        print(f"✅ 场景配置存在")

    audio_dir = base_dir / f"public/audio/narrations/{course_id}"
    yunxi_dir = audio_dir / "yunxi"

    if not audio_dir.exists():
        errors.append(f"音频目录不存在: {audio_dir}")
    else:
        print(f"✅ 音频目录存在")

    if not yunxi_dir.exists():
        errors.append(f"男声音频目录不存在: {yunxi_dir}")
    else:
        print(f"✅ 男声音频目录存在")

    # 2. 音频文件检查
    print(f"\n--- 音频文件检查 ---")

    xiaoxiao_files = list(audio_dir.glob("*.mp3"))
    yunxi_files = list(yunxi_dir.glob("*.mp3")) if yunxi_dir.exists() else []

    print(f"女声音频数量: {len(xiaoxiao_files)}")
    print(f"男声音频数量: {len(yunxi_files)}")

    if len(xiaoxiao_files) != len(yunxi_files):
        errors.append(f"音频数量不一致: 女声 {len(xiaoxiao_files)}, 男声 {len(yunxi_files)}")

    for f in xiaoxiao_files + yunxi_files:
        if f.stat().st_size < 1000:
            errors.append(f"音频文件过小或为空: {f.name} ({f.stat().st_size} bytes)")

    # 3. Manifest 检查
    print(f"\n--- Manifest 检查 ---")

    for voice_dir, expected_key in [(audio_dir, 'xiaoxiao'), (yunxi_dir, 'yunxi')]:
        manifest_path = voice_dir / "manifest.json"
        if manifest_path.exists():
            with open(manifest_path) as f:
                data = json.load(f)
                print(f"{expected_key} voice_key: {data.get('voice_key', 'N/A')}")
                print(f"{expected_key} 总时长: {data.get('total_duration', 0):.1f}秒")
                print(f"{expected_key} 条目数: {len(data.get('files', []))}")

                if data.get('voice_key') != expected_key:
                    errors.append(f"{expected_key} manifest voice_key 错误: {data.get('voice_key')}")

                for item in data.get('files', []):
                    if item.get('duration', 0) < 0.5:
                        warnings.append(f"音频时长过短: {item['line_id']} ({item['duration']}秒)")
        else:
            errors.append(f"{expected_key} manifest.json 不存在")

    # 4. 输出结果
    print(f"\n{'='*50}")
    print(f"质检结果")
    print(f"{'='*50}")

    if errors:
        print(f"\n❌ 错误 ({len(errors)}):")
        for e in errors:
            print(f"  - {e}")

    if warnings:
        print(f"\n⚠️ 警告 ({len(warnings)}):")
        for w in warnings:
            print(f"  - {w}")

    if not errors and not warnings:
        print(f"\n✅ 所有检查通过!")

    return len(errors) == 0

if __name__ == "__main__":
    if len(sys.argv) < 2:
        print("用法: python scripts/qa_narration.py {course-id}")
        sys.exit(1)

    course_id = sys.argv[1]
    success = check_narration(course_id)
    sys.exit(0 if success else 1)
```

---

## 六、常见错误及规避方法

### 错误 1：动画与口播内容不匹配

**症状**：口播说"3 乘 4"，动画显示"5 乘 3"

**原因**：`lineState.params` 缺失或参数错误

**规避方法**：
```typescript
// ❌ 错误：缺少 params
lineState: {
  show: { group1: true, group2: true },
}

// ✅ 正确：必须指定完整 params，且与口播文本一致
lineState: {
  params: { num1: 3, num2: 4, operation: 'multiplication' },
  show: { group1: true, group2: true },
}
```

### 错误 2：切换段落后动画类型错误

**症状**：讲减法时显示加法动画

**原因**：`params.operation` 缺失，使用了默认值

**规避方法**：每个场景配置都必须显式指定操作类型

### 错误 3：声音切换无效

**症状**：切换声音后还是同一个人的声音

**原因**：只生成了一套音频，或音频文件放错目录

**规避方法**：
```bash
# 必须执行两次音频生成
python scripts/generate_audio.py {id} --voice xiaoxiao
python scripts/generate_audio.py {id} --voice yunxi

# 验证目录结构
ls -la public/audio/narrations/{id}/
ls -la public/audio/narrations/{id}/yunxi/
```

### 错误 4：音频文件缺失或损坏

**症状**：播放到某一行时没有声音

**原因**：音频文件未生成或大小为 0

**规避方法**：
```bash
# 检查空文件
find public/audio/narrations/{id} -name "*.mp3" -size 0

# 检查文件数量
echo "口播行数: $(grep -c "id:" src/narrations/scripts/{id}.ts)"
echo "女声音频: $(ls public/audio/narrations/{id}/*.mp3 | wc -l)"
echo "男声音频: $(ls public/audio/narrations/{id}/yunxi/*.mp3 | wc -l)"
```

### 错误 5：进度条/时间显示异常

**症状**：时间显示为 0:00 或进度条不动

**原因**：manifest.json 中的 duration 数据缺失

**规避方法**：
```bash
# 检查 manifest 中的 total_duration
jq '.total_duration' public/audio/narrations/{id}/manifest.json
jq '.total_duration' public/audio/narrations/{id}/yunxi/manifest.json
```

### 错误 6：稿件重复加载导致无限渲染

**症状**：浏览器控制台报错 Maximum update depth exceeded

**原因**：loadScript 被反复调用触发 Provider re-render

**规避方法**：使用 ref 记录已加载稿件 ID，实现幂等加载
```typescript
const loadedScriptIdRef = useRef<string | null>(null)

const loadScript = useCallback(async (newScript: NarrationScript) => {
  if (loadedScriptIdRef.current === newScript.id) return  // 幂等检查
  loadedScriptIdRef.current = newScript.id
  setScript(newScript)
  // ...加载音频清单
}, [])
```

---

## 七、状态管理参考实现

### 7.1 播放状态

```typescript
interface PlaybackState {
  isNarrationMode: boolean      // 是否处于讲解模式
  isPresenterMode: boolean      // 是否处于全屏演示模式
  isPlaying: boolean            // 是否正在播放
  currentSectionIndex: number   // 当前段落索引
  currentLineIndex: number      // 当前行索引
  progress: number              // 当前行播放进度 (0-1)
  completedSections: Set<number> // 已完成的段落
}
```

### 7.2 核心方法

| 方法 | 功能 |
|------|------|
| `loadScript(script)` | 加载稿件和音频清单（幂等） |
| `startNarration()` | 开始讲解（从第 1 句开始） |
| `exitNarration()` | 退出讲解（停止音频、重置状态） |
| `play()` / `pause()` | 播放/暂停 |
| `togglePlay()` | 切换播放/暂停 |
| `nextLine()` / `prevLine()` | 下一句/上一句 |
| `jumpToLine(sectionIdx, lineIdx)` | 跳转到指定行 |
| `setVoice(voice)` | 切换语音角色 |
| `setPlaybackRate(rate)` | 设置播放速度 |

### 7.3 自动播放机制

```
播放第 N 句
    │
    ▼
音频 ended 事件
    │
    ├── 还有下一句 ──▶ 自动播放第 N+1 句
    │
    └── 当前段落最后一句
            │
            ├── 还有下一段落 ──▶ 自动播放下一段第 1 句
            │
            └── 全部播放完成 ──▶ 停止播放
```

### 7.4 音频预加载

为提升用户体验，在播放当前句时预加载下一句的音频：

```typescript
const preloadNext = useCallback((sectionIdx: number, lineIdx: number) => {
  // 计算下一句的位置
  let nextSec = sectionIdx, nextLine = lineIdx + 1
  if (nextLine >= section.lines.length) {
    nextSec = sectionIdx + 1
    nextLine = 0
  }
  // 创建 Audio 对象让浏览器开始下载
  const preload = new Audio()
  preload.preload = 'auto'
  preload.src = audioPath
}, [])
```

---

## 八、类型系统参考

### 8.1 口播稿件类型

```typescript
// 难度等级
type DifficultyLevel = 'beginner' | 'elementary' | 'intermediate' | 'advanced' | 'expert'

// 段落类型
type SectionType =
  | 'intro' | 'concept' | 'formula' | 'animation'
  | 'interaction' | 'example' | 'application' | 'summary'

// 动画动作类型
type AnimationActionType =
  | 'setWaveType' | 'setParams' | 'startAnimation'
  | 'stopAnimation' | 'highlight' | 'scrollTo' | 'reset'

// 单条讲解内容
interface NarrationLine {
  id: string                    // 唯一标识
  text: string                  // 口播文字
  duration?: number             // 音频时长（生成后填充）
  highlight?: string            // 高亮的 UI 选择器
  formula?: string              // LaTeX 公式
  animation?: AnimationConfig   // 动画触发
}

// 讲解段落
interface NarrationSection {
  id: string
  type: SectionType
  title: string
  trigger?: { type: TriggerType; condition?: string; delay?: number }
  lines: NarrationLine[]
}

// 完整口播稿件
interface NarrationScript {
  id: string
  title: string
  subtitle?: string
  difficulty: DifficultyLevel
  targetAge: string
  voice: VoiceRole
  meta: { author?: string; version: string; createdAt: string; updatedAt: string }
  objectives: string[]
  prerequisites?: string[]
  sections: NarrationSection[]
  furtherReading?: { title: string; description: string; link?: string }[]
}
```

### 8.2 场景配置类型

```typescript
// 逐句动画状态配置
interface LineAnimationState {
  show?: Record<string, boolean | number>      // 控制显示哪些元素
  highlight?: string[]                           // 高亮元素列表
  animate?: { type: string; target?: string; duration?: number }
  params?: Record<string, unknown>              // 动画参数（必须与口播匹配）
  annotation?: { text: string; position: 'top' | 'bottom' | 'left' | 'right' }
}

// 讲解行与场景的映射
interface NarrationLineScene {
  lineId: string              // 对应的讲解行 ID
  sectionId: string           // 对应的段落 ID
  scene: SceneConfig          // 场景配置
  lineState?: LineAnimationState  // 逐句动画状态
}
```

---

## 九、完整制作流程总结

```
┌─────────────────────────────────────────────────────────────┐
│                    讲解动画制作流程                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. 编写口播稿件                                             │
│     └── src/narrations/scripts/{course-id}.ts               │
│         └── 7 个标准段落，每句 15-40 字                      │
│                                                             │
│  2. 设计场景配置（每行必须有 lineState.params）              │
│     └── src/components/NarrationPresenter/{id}Scenes.ts     │
│         └── 行数 = 口播行数，ID 完全对齐                     │
│                                                             │
│  3. 创建场景组件                                             │
│     └── src/components/NarrationPresenter/scenes/{Id}/      │
│         └── 复用实验页面可视化逻辑                            │
│                                                             │
│  4. 注册到 NarrationPresenter.tsx                           │
│     ├── sceneConfigMap 添加配置                              │
│     ├── SceneRendererFactory 添加 lazy import               │
│     └── renderScene 添加分发逻辑                             │
│                                                             │
│  5. 生成双声音频                                             │
│     ├── generate_audio.py {id} --voice xiaoxiao             │
│     └── generate_audio.py {id} --voice yunxi                │
│                                                             │
│  6. 执行质检                                                 │
│     ├── python scripts/qa_narration.py {id}                 │
│     ├── npx tsc --noEmit                                    │
│     └── npm run dev (手动测试)                               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 单个课程预计耗时

| 阶段 | 耗时 |
|------|------|
| 稿件编写 | 30-60 分钟 |
| 音频生成 | 10-20 分钟 |
| 场景配置 | 20-40 分钟 |
| 注册集成 | 10-20 分钟 |
| 质检测试 | 15-30 分钟 |
| **总计** | **1.5-3 小时** |

---

## 十、迁移到其他领域的建议

本 Skill 虽然源自数学可视化项目，但方法论完全通用。迁移到其他领域时：

### 10.1 需要调整的部分

| 项目 | 数学领域 | 其他领域调整 |
|------|----------|-------------|
| 场景类型 | waveform, spectrum, formula | 替换为领域专属可视化（如分子结构图、电路图、流程图） |
| 动画参数 | waveType, frequency, terms | 替换为领域参数（如 reactionRate, temperature, voltage） |
| 段落结构 | intro/concept/formula/... | 可保留，或按领域知识结构调整 |
| TTS 术语 | 数学符号读法 | 调整为领域术语读法 |

### 10.2 保持不变的核心

1. **逐句同步原则**：每句口播 → 一个场景状态
2. **双声音频要求**：必须生成男声 + 女声
3. **ID 对齐约束**：稿件 ID = 场景 ID = 音频文件名
4. **质检流程**：文件完整性 + 数量一致性 + 内容匹配 + 音频质量
5. **幂等加载**：避免重复加载导致的无限渲染

### 10.3 技术栈无关性

本 Skill 的方法论与具体技术栈无关：
- **前端框架**：React / Vue / Angular / Svelte 均可
- **可视化库**：Plotly / D3.js / Three.js / Canvas 均可
- **TTS 服务**：Edge TTS / Azure TTS / Google TTS / 本地 TTS 均可
- **音频格式**：MP3 / OGG / WAV 均可（推荐 MP3，兼容性最好）

---

## 十一、最佳实践清单

### 编写稿件时

- [ ] 每句 15-40 字，一个概念一句话
- [ ] 口语化表达，避免书面语
- [ ] 首次出现术语时给出解释
- [ ] 动画演示行给用户观察时间
- [ ] 年龄适配的语言风格
- [ ] 包含 7 个标准段落

### 配置场景时

- [ ] 每行口播都有对应的场景配置
- [ ] `lineId` 和 `sectionId` 与稿件完全匹配
- [ ] `lineState.params` 中的数值与口播文本一致
- [ ] 操作类型显式指定（不依赖默认值）
- [ ] 交互场景配置 `interactive` 选项

### 生成音频时

- [ ] 生成女声 + 男声两套音频
- [ ] manifest.json 的 voice_key 正确
- [ ] 音频文件大小 > 10KB
- [ ] 音频时长 > 0.5 秒

### 质检时

- [ ] 文件完整性检查通过
- [ ] 数量一致性检查通过（行数 = 场景数 = 音频数）
- [ ] 内容匹配检查通过（口播数值 = params 数值）
- [ ] TypeScript 编译无错误
- [ ] 手动播放测试通过
- [ ] 声音切换正常
- [ ] 进度条跳转正常
- [ ] 暂停时可交互

---

## 十二、版本历史

| 版本 | 日期 | 修改内容 |
|------|------|----------|
| 1.0 | 2026-06-20 | 初始版本，提炼自 mathviz 开源项目 |

---

*本 Skill 文档可自由用于任何教育可视化项目。核心方法论源自 [mathviz](https://github.com/zhangifonly/mathviz) 项目的实践总结。*
