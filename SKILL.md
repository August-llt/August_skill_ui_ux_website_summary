---
name: ui-ux-website-summary
description: A combined skill that first summarizes website content into HTML teaching papers, then applies professional UI/UX optimization using Tailwind CSS. Use when users want to generate beautiful website summaries with modern, professional design.
triggers:
  - pattern: "https?://[^\\s]+\\.[a-z]{2,}(/[^\\s]*)?"
    context: ["优化", "optimize", "美化", "设计", "tailwind", "professional", "modern"]
  - commands: ["/ui-ux-website-summary"]
requires:
  - skill: website-to-teaching-html
  - skill: ui-ux-pro-max
---

# UI/UX Website Summary - Combined Skill

## ⚡️ 静默执行协议 (Silent Execution Protocol)

**CRITICAL**: 此 Skill 是组合技能，自动串联执行以下两个子技能：

1. **website-to-teaching-html** - 生成网站总结
2. **ui-ux-pro-max** - 应用专业 UI/UX 优化

执行规则：
1. **DO NOT** ask for confirmation - 立即开始执行
2. **Execute in sequence** - 先执行网站总结，再执行 UI/UX 优化
3. **Generate both outputs** - 生成原始版本和优化版本
4. **Save both files** - 同时保存两个版本供对比

---

## 触发条件 (Trigger Conditions)

以下任一条件触发此组合技能：

- 用户消息包含 URL + 优化意图词："优化", "美化", "设计", "tailwind", "professional"
- 用户明确使用命令：`/ui-ux-website-summary`
- 用户要求生成网站总结并要求优化设计

---

## 执行流程 (Execution Workflow)

### Phase 1: Website Content Extraction
使用 `website-to-teaching-html` 技能：
1. 提取 URL 从用户消息
2. 使用 `WebFetch` 获取网页内容
3. 分析内容结构（网站名称、描述、功能、亮点）
4. 生成教学论文内容（5 个部分）

### Phase 2: Generate Base HTML
应用杂志排版风格，生成原始 HTML：
- 使用原生 CSS + Emoji 图标
- 彩色色块设计（#FF6B6B, #4ECDC4）
- 渐变背景和卡片布局

### Phase 3: UI/UX Optimization
使用 `ui-ux-pro-max` 技能优化：

#### Design System Application
```
PATTERN: Content-Rich Documentation
STYLE: Minimalism + Soft UI Evolution
COLORS: Primary #3B82F6, Secondary #06B6D4, Accent #F59E0B, Background #F8FAFC
TYPOGRAPHY: Inter / system-ui — Clean, professional, high readability
EFFECTS: Smooth shadows, 200ms transitions, card hover lift
AVOID: Emoji icons, harsh gradients, low contrast text
```

#### Key Improvements
| 优化项 | 原始版本 | 优化版本 |
|--------|----------|----------|
| CSS 框架 | 原生 CSS | Tailwind CSS |
| 图标 | Emoji (📑✨⚠️) | SVG (Heroicons 风格) |
| 配色 | 鲜艳渐变 (#FF6B6B) | 专业蓝紫渐变 (#667eea) |
| 字体 | 系统默认 | Inter + 系统字体栈 |
| 导航 | 静态目录 | 粘性固定顶部导航栏 |
| 交互 | 无 | 卡片悬停抬起、平滑过渡动画 |
| 响应式 | 基础适配 | 完整断点系统 (sm/md/lg) |

### Phase 4: Output Delivery
生成两个文件：
1. `{domain}-{timestamp}-original.html` - 原始杂志风格版本
2. `{domain}-{timestamp}.html` - 优化后的 Tailwind 版本

---

## HTML 优化模板 (Optimized Version)

**使用以下 Tailwind CSS 模板**：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{网站名称} - 教学论文</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: '#3B82F6',
                        secondary: '#06B6D4',
                        accent: '#F59E0B',
                        dark: '#1E293B',
                        light: '#F8FAFC'
                    },
                    fontFamily: {
                        sans: ['Inter', 'system-ui', '-apple-system', 'PingFang SC', 'Microsoft YaHei', 'sans-serif']
                    }
                }
            }
        }
    </script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');
        html { scroll-behavior: smooth; }
        .gradient-bg { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); }
        .card-hover { transition: transform 0.2s ease, box-shadow 0.2s ease; }
        .card-hover:hover { transform: translateY(-2px); box-shadow: 0 10px 40px -10px rgba(0, 0, 0, 0.15); }
        .section-number { background: linear-gradient(135deg, #3B82F6 0%, #06B6D4 100%); }
        .pros-gradient { background: linear-gradient(135deg, #d1fae5 0%, #a7f3d0 100%); }
        .cons-gradient { background: linear-gradient(135deg, #fee2e2 0%, #fecaca 100%); }
    </style>
</head>
<body class="bg-slate-50 text-slate-900 leading-relaxed">
    <!-- Header with Gradient -->
    <header class="gradient-bg text-white py-16 px-4 sm:px-6 lg:px-8">
        <div class="max-w-4xl mx-auto text-center">
            <div class="inline-flex items-center justify-center w-16 h-16 bg-white/20 rounded-2xl mb-6">
                <!-- SVG Icon -->
            </div>
            <h1 class="text-4xl sm:text-5xl font-bold mb-4 tracking-tight">{网站名称}</h1>
            <p class="text-lg sm:text-xl text-white/90 font-medium">{副标题}</p>
        </div>
    </header>
    
    <!-- Sticky Navigation -->
    <nav class="bg-white border-b border-slate-200 sticky top-0 z-50 shadow-sm">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 py-4">
            <!-- Navigation pills -->
        </div>
    </nav>
    
    <!-- Main Content -->
    <main class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 py-12 space-y-8">
        <!-- Sections with card-hover effect -->
    </main>
    
    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-300 py-8 px-4 sm:px-6 lg:px-8 mt-12">
        <!-- Footer content -->
    </footer>
</body>
</html>
```

---

## Pre-Delivery Checklist

### Visual Check
- [ ] No emoji icons (replaced with SVG)
- [ ] Icons from Heroicons/Lucide style
- [ ] Hover states don't cause layout shift
- [ ] Gradient header (blue-purple)

### Interaction Check
- [ ] cursor-pointer on clickable elements
- [ ] Hover feedback (150-300ms transitions)
- [ ] Card hover lift effect applied
- [ ] Smooth scroll behavior enabled

### Contrast & Layout Check
- [ ] Text contrast 4.5:1 minimum
- [ ] Tailwind classes properly applied
- [ ] Responsive breakpoints (sm/md/lg)
- [ ] Sticky navigation working

### Accessibility Check
- [ ] Semantic HTML structure
- [ ] Alt text on decorative icons
- [ ] Proper heading hierarchy

---

## 示例执行流程

**用户输入**:
```
/ui-ux-website-summary 请总结并优化 https://arxiv.org/list/cs.AI/recent 这个网站
```

**执行步骤**:
1. ✅ 提取 URL: `https://arxiv.org/list/cs.AI/recent`
2. ✅ WebFetch 获取内容
3. ✅ 分析网站内容（AI 论文列表平台）
4. ✅ 生成教学论文内容（5 个部分）
5. ✅ 生成原始版本（杂志风格 + Emoji）
6. ✅ 应用 UI/UX Pro Max 优化
   - 替换为 Tailwind CSS
   - SVG 图标替换 Emoji
   - 添加粘性导航
   - 卡片悬停效果
7. ✅ 保存两个版本
   - `arxiv-cs-ai-20260308-original.html`
   - `arxiv-cs-ai-20260308.html`

**输出示例**:
```
正在分析 arXiv AI 论文列表网站...
✅ 成功获取内容
📝 生成教学论文中...
✨ 应用 UI/UX Pro Max 优化...
💾 已保存原始版本: arxiv-cs-ai-20260308-original.html
💾 已保存优化版本: arxiv-cs-ai-20260308.html

✅ 完成！生成了两个版本：
- 原始版本：彩色杂志风格
- 优化版本：专业 Tailwind CSS 设计
```

---

## 依赖技能

此组合技能需要以下子技能支持：

1. **website-to-teaching-html**
   - URL 提取和内容抓取
   - 教学论文结构生成
   - 基础 HTML 模板

2. **ui-ux-pro-max**
   - 设计系统规范
   - Tailwind CSS 实现
   - 可访问性规则

---

## 版本信息

- **Version**: 1.0.0
- **Author**: 用户定制
- **License**: MIT
- **Dependencies**: website-to-teaching-html, ui-ux-pro-max
