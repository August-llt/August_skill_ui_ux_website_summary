# UI/UX Website Summary - Cursor Combined Skill

A powerful Cursor IDE skill that combines website content extraction with professional UI/UX optimization. It first generates a teaching paper from website content, then applies modern Tailwind CSS design to create beautiful, professional documentation.

## 🎯 What It Does

This combined skill automates a two-step workflow:

1. **Extract & Summarize** (website-to-teaching-html)
   - Fetches website content using WebFetch
   - Analyzes structure and key information
   - Generates 5-section teaching paper

2. **Design & Optimize** (ui-ux-pro-max)
   - Applies professional design system
   - Replaces emojis with SVG icons
   - Implements Tailwind CSS
   - Adds smooth interactions

## 🚀 Usage

In Cursor, type:
```
/ui-ux-website-summary 请总结并优化 https://example.com
```

Or with context:
```
帮我生成 https://arxiv.org/list/cs.AI/recent 的网站总结并优化设计
```

## 📦 Output Files

The skill generates **two versions** for comparison:

| File | Description | Design |
|------|-------------|--------|
| `{domain}-{timestamp}-original.html` | Original version | Magazine-style with emojis, native CSS |
| `{domain}-{timestamp}.html` | Optimized version | Professional Tailwind CSS with SVG icons |

## ✨ Key Features

### Original Version
- Magazine-style colorful blocks
- Gradient backgrounds (#FF6B6B, #4ECDC4)
- Emoji icons (📑✨⚠️)
- Native CSS styling

### Optimized Version
- **Tailwind CSS** framework
- **SVG icons** (Heroicons style)
- **Inter font** + system font stack
- **Blue-purple gradient** header
- **Sticky navigation** bar
- **Card hover effects**
- **Responsive design** (sm/md/lg breakpoints)

## 🎨 Design System

```
PATTERN: Content-Rich Documentation
STYLE: Minimalism + Soft UI Evolution
COLORS:
  - Primary: #3B82F6 (Blue)
  - Secondary: #06B6D4 (Cyan)
  - Accent: #F59E0B (Amber)
  - Background: #F8FAFC (Slate-50)
  - Text: #1E293B (Slate-900)
TYPOGRAPHY: Inter / system-ui — Clean, professional
EFFECTS: Smooth shadows, 200ms transitions, card hover lift
```

## 📋 Content Structure

Both versions include the same 5 sections:
1. **Website Overview** - What the site does
2. **Core Highlights** - Key features and technical highlights
3. **Usage Scenarios** - Typical use cases
4. **Pros & Cons** - Advantages and limitations
5. **Summary & Recommendations** - Final thoughts

## 🛠 Installation

1. Ensure you have both prerequisite skills installed:
   - `website-to-teaching-html`
   - `ui-ux-pro-max`

2. Copy this skill to Cursor skills directory:
   - macOS: `~/.cursor/skills/ui-ux-website-summary/SKILL.md`
   - Windows: `%USERPROFILE%\.cursor\skills\ui-ux-website-summary\SKILL.md`

3. Restart Cursor IDE

4. Use with `/ui-ux-website-summary` command

## 📝 Example

**Input**:
```
/ui-ux-website-summary 请总结并优化 https://arxiv.org/list/cs.AI/recent
```

**Output**:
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

## 🔧 Technical Details

- **Trigger Pattern**: `https?://[^\s]+\.[a-z]{2,}(/[^\s]*)?`
- **Execution Mode**: Sequential (first summary, then optimization)
- **Output Count**: 2 files per URL
- **CDN Dependencies**: Tailwind CSS (via CDN)
- **Font**: Inter (Google Fonts)

## 📁 Dependencies

This combined skill requires:

1. **website-to-teaching-html**
   - URL extraction
   - Web content fetching
   - Teaching paper structure

2. **ui-ux-pro-max**
   - Design system rules
   - Tailwind implementation
   - Accessibility guidelines

## 🎓 Learning from Examples

Compare the two versions to understand the design transformation:

| Element | Original | Optimized |
|---------|----------|-----------|
| Header | Pink-teal gradient | Blue-purple gradient |
| Icons | 📑 Emoji | SVG icons |
| CSS | Native styles | Tailwind classes |
| Navigation | Static | Sticky |
| Cards | Simple shadows | Hover lift effect |
| Responsive | Basic | Full breakpoints |

## 📄 License

MIT License
