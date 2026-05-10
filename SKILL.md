---
name: project-code-explainer
description: Use when the user wants to generate an HTML explanation page for a project's codebase, especially for interview/portfolio purposes, or says "生成项目解说页", "代码可视化", "项目概览页面", "面试展示页", "explain this project as a web page"
---

# Project Code Explainer

Generate a stunning, interview-ready HTML page that tells the story of a project through its **technical challenges** — not a dry documentation page, but a narrative scroll experience that makes both HR and technical interviewers say "wow".

## When to Use

- User asks to generate a project explanation/showcase page
- User says "生成项目解说页", "面试展示页", "代码可视化", "项目概览页面"
- User wants a visual HTML overview of a project for portfolio/interview purposes

## When NOT to Use

- User wants API docs only → use api-documentation tools
- User wants a single file explanation → just explain inline
- User wants to deploy a docs site → use Mintlify/Docusaurus

## Core Workflow

```dot
digraph workflow {
  "1. Scan project" -> "2. Read source files";
  "2. Read source files" -> "3. Analyze architecture";
  "3. Analyze architecture" -> "4. Identify challenges";
  "4. Identify challenges" -> "5. User confirms challenges";
  "5. User confirms challenges" -> "6. Generate HTML";
  "6. Generate HTML" -> "7. Write & open";
}
```

### Step 1: Scan Project Structure

```bash
find . -type f -not -path '*/node_modules/*' -not -path '*/.git/*' -not -path '*/dist/*' -not -path '*/build/*' -not -path '*/.next/*' -not -path '*/__pycache__/*' -not -path '*/.cache/*' | head -200
cat package.json 2>/dev/null | head -50
cat pyproject.toml 2>/dev/null | head -50
```

### Step 2: Read Source Files

Read key files in parallel. Prioritize:
1. **Entry points**: main.ts, index.ts, app.tsx, main.py
2. **Config files**: vite.config, next.config, tsconfig
3. **Core modules**: files in src/, lib/, app/, pages/
4. **Routing**: router/route definitions
5. **Data models**: schema/model/type definitions
6. **API layer**: route handlers, service files
7. **Performance code**: lazy loading, caching, optimization logic
8. **Complex logic**: auth, state management, data transformation

**Stop at ~30 files** — enough for architecture, not every line.

### Step 3: Analyze Architecture

Identify:
- **Tech stack**: Framework, language, build tool, UI library, state management
- **Directory structure**: What each top-level directory contains
- **Module relationships**: Import graph, data flow direction
- **Core patterns**: Rendering strategy, state management, API design
- **Entry points**: How the app boots, routing structure

### Step 4: Identify Technical Challenges

**This is the most critical step.** From the codebase analysis, identify 3-6 candidate technical challenges. Look for:

- **Performance**: Large list rendering, bundle optimization, lazy loading, caching strategies
- **Complex state**: Cross-component state sharing, real-time sync, optimistic updates
- **Architecture**: Micro-frontend, plugin system, dynamic module loading
- **Auth/Security**: Token management, permission systems, CSRF protection
- **Data handling**: Complex data transformation, pagination, infinite scroll, offline support
- **Animation/Interaction**: Complex transitions, gesture handling, drag-and-drop
- **Engineering**: Custom build tools, CI/CD pipelines, testing strategies
- **Compatibility**: Cross-browser, responsive, accessibility

For each challenge, draft:
- **Title**: 5-10 word summary (e.g., "Virtual Scrolling for 100K+ Row Tables")
- **Problem**: What was the challenge and why was it hard
- **Solution**: Your approach and why you chose it over alternatives
- **Key code**: The 10-20 line snippet that shows the core implementation
- **Result**: Measurable outcome (performance number, bug eliminated, etc.)

### Step 5: User Confirms Challenges

**MANDATORY: Present the candidate challenges to the user before generating HTML.**

Display them as a numbered list:

```
我分析了项目代码，识别出以下技术难点：

1. ⚡ [Title] — [One-line problem summary]
2. ⚡ [Title] — [One-line problem summary]
3. ⚡ [Title] — [One-line problem summary]
...

请确认：
- 需要删除哪些？
- 需要修改哪些描述？
- 有没有遗漏的难点？
- 顺序需要调整吗？
```

Wait for user confirmation before proceeding. Adjust based on their feedback.

### Step 6: Generate HTML

Use the template in `template.html`. Fill all placeholders based on Steps 3-5.

**Output file**: `project-explainer.html` in the project root (or user-specified path)

### Step 7: Write & Open

Write the file, then open in browser:

```bash
open project-explainer.html
```

## HTML Template Sections

| Section | Content | Audience |
|---------|---------|----------|
| Hero | Project name + one-line pitch + tech tags + role | HR (3-second impression) |
| Background | Why this project + Before/After comparison + your role | HR + Tech |
| Challenge #1-N | Problem (bullet list) → Solution (bullet list) → Key Code → Result | Tech (deep dive) |
| Architecture | Mermaid diagram + directory structure | Tech (big picture) |
| Results | Metrics with comparison text + launch status + impact | HR + Tech |

## Template Placeholders

| Placeholder | Description |
|-------------|-------------|
| `{{PROJECT_NAME}}` | Project name |
| `{{ROLE_LABEL}}` | Role badge (e.g. "Frontend SDK · Alipay") |
| `{{ONE_LINE_PITCH}}` | One-line project pitch |
| `{{TECH_TAGS}}` | `<span class="tech-tag">...</span>` for each tech |
| `{{BACKGROUND_TITLE}}` | Background section heading |
| `{{BACKGROUND_PROBLEM}}` | Background paragraph |
| `{{BEFORE_ITEMS}}` | `<li>` items for "Before" card (pain points) |
| `{{AFTER_ITEMS}}` | `<li>` items for "After" card (solutions) |
| `{{MY_ROLE}}` | Role description |
| `{{SIDE_NAV_CHALLENGES}}` | Side nav entries for each challenge |
| `{{CHALLENGES}}` | Full challenge section HTML |
| `{{ARCHITECTURE_DIAGRAM}}` | Mermaid diagram content |
| `{{DIRECTORY_STRUCTURE}}` | Directory tree text |
| `{{RESULT_CARDS}}` | Result card HTML with `.comparison` spans |
| `{{GENERATED_DATE}}` | Date string |

## Challenge Section Guidelines

Each challenge MUST follow the four-part structure:

1. **Problem** (bullet list): What was hard and why. Use `<ul><li>` with structured bullet points. Each bullet should start with a key phrase in `<strong>`, followed by explanation. Written so HR can understand the general idea.
2. **Solution** (bullet list): Your approach, what alternatives you considered, why this one. Use `<ul><li>` with structured bullet points. Wrap key class/function names in `<code>`. Technical depth for interviewers.
3. **Key Code** (10-20 lines): The essential snippet. Highlight the critical lines with comments. Not the whole file — the aha moment.
4. **Result** (1 sentence with data + 1 comparison sentence): "First Contentful Paint improved from 3.2s to 0.8s", "Eliminated 90% of re-renders". The comparison sentence goes in `result-detail`.

### Challenge HTML Structure

Each challenge block uses CSS classes for visual differentiation:
- Problem card: `<div class="challenge-block problem">` — red accent bullet points (→)
- Solution card: `<div class="challenge-block solution">` — green accent bullet points (→)
- Use `<strong>` for key terms, `<code>` for class/function names inside `<li>` items

Example Problem block:
```html
<div class="challenge-block problem reveal">
  <div class="challenge-block-label">
    <span class="icon" style="background: var(--gradient-2);">!</span>
    <span style="color: var(--accent-2);">Problem</span>
  </div>
  <ul>
    <li><strong>Hardcoded modules</strong> — collectors and recognizers are tightly coupled, making it impossible to add new behavior types without modifying engine core</li>
    <li><strong>No lifecycle hooks</strong> — business logic cannot intercept or observe the recognition pipeline</li>
  </ul>
</div>
```

### Side Navigation

The side nav uses a **two-level structure** with Chinese labels. Top-level items (概览, 背景, 架构, 成果) use `class="side-nav-item"`, challenge sub-items use `class="side-nav-item sub"` and are grouped under a `side-nav-group` with a `side-nav-group-label`.

```html
<nav class="side-nav" id="sideNav">
  <a class="side-nav-item active" href="#hero" data-section="hero">
    <span class="side-nav-dot"></span>
    <span class="side-nav-label">概览</span>
  </a>
  <a class="side-nav-item" href="#background" data-section="background">
    <span class="side-nav-dot"></span>
    <span class="side-nav-label">背景</span>
  </a>
  <div class="side-nav-divider"></div>
  <div class="side-nav-group">
    <div class="side-nav-group-label">技术难点</div>
    <a class="side-nav-item sub" href="#challenge-1" data-section="challenge-1">
      <span class="side-nav-dot"></span>
      <span class="side-nav-label">短标题(中文)</span>
    </a>
    <!-- more challenge sub-items -->
  </div>
  <div class="side-nav-divider"></div>
  <a class="side-nav-item" href="#architecture" data-section="architecture">
    <span class="side-nav-dot"></span>
    <span class="side-nav-label">架构</span>
  </a>
  <a class="side-nav-item" href="#results" data-section="results">
    <span class="side-nav-dot"></span>
    <span class="side-nav-label">成果</span>
  </a>
</nav>
```

**Important**: All labels must be in Chinese. Challenge sub-items should use short titles (2-5 chars). The `{{SIDE_NAV_CHALLENGES}}` placeholder should be replaced with `side-nav-item sub` entries inside the `side-nav-group`.

### Code Copy Button

Every code block already has a copy button in the template. No need to add it manually.

### Result Cards with Comparison

Result cards should include a `.comparison` span showing before→after metrics:
```html
<div class="result-card">
  <div class="value">O(Δn)</div>
  <div class="label">Match Complexity</div>
  <div class="comparison">O(n²) → O(Δn)</div>
</div>
```

## Code Snippet Guidelines

- Only show code related to technical challenges — not random file listings
- 10-20 lines max per snippet — extract the essential part
- Add inline comments highlighting the key technique
- Use Prism.js for syntax highlighting

## Style Rules

- **Narrative scroll**: Each section is a full/near-full viewport block
- **Scroll animations**: Fade-in on scroll using IntersectionObserver
- **Dark/light alternation**: Hero dark → challenges light → architecture dark → results light
- **Typography**: Large headings, generous whitespace, minimal text
- **Challenge cards**: Gradient accent borders, icon headers, clear visual hierarchy
- **Mermaid diagrams**: Dark theme matching the page
- **Fully self-contained**: All CSS/JS inline, only CDN for Prism.js and Mermaid
- **Mobile responsive**: Stack on mobile, side-by-side on desktop

## Mermaid Syntax Rules (MUST follow)

Mermaid is extremely sensitive to syntax errors. Breaking any of these rules will cause the diagram to render as raw text instead of a visual diagram.

### 1. No indentation inside `<pre class="mermaid">`

Mermaid content inside `<pre>` MUST start at column 0 (no leading spaces). Indentation breaks parsing.

```html
<!-- WRONG — indented, will render as raw text -->
<pre class="mermaid">
    graph TD
        A --> B
</pre>

<!-- CORRECT — no indentation -->
<pre class="mermaid">
graph TD
A --> B
</pre>
```

### 2. Subgraph labels with CJK or special characters MUST use `id["label"]` syntax

Mermaid v10 requires an explicit ID + quoted label for subgraphs when the label contains Chinese, Japanese, Korean, spaces, or special characters.

```mermaid
<!-- WRONG — bare CJK label, will fail -->
subgraph 定时任务
    A --> B
end

<!-- CORRECT — id + quoted label -->
subgraph S1["定时任务"]
    A --> B
end
```

### 3. Node labels with CJK or special characters MUST use double quotes

```mermaid
<!-- WRONG -->
A[飞书通知卡片] --> B[Callback Server]

<!-- CORRECT -->
A["飞书通知卡片"] --> B["Callback Server"]
```

### 4. Edge labels with CJK or special characters MUST use double-quoted strings

```mermaid
<!-- WRONG -->
A -->|点击开始学习| B

<!-- CORRECT -->
A -->|"点击开始学习"| B
```

### 5. Use `mermaid.run()` for v10+ initialization

Mermaid v10+ changed the initialization API. `startOnLoad: true` is deprecated.

```html
<script>
  mermaid.initialize({
    startOnLoad: false,
    theme: 'dark',
    securityLevel: 'loose',
    flowchart: { useMaxWidth: true, htmlLabels: true, curve: 'basis' }
  });
  document.addEventListener('DOMContentLoaded', function() {
    mermaid.run({ querySelector: '.mermaid' });
  });
</script>
```

### Complete example (copy this pattern)

```html
<pre class="mermaid">
graph TD
subgraph S1["数据采集"]
A["YouTube API"] -->|"拉取视频"| B["rss_monitor.py"]
end
subgraph S2["用户交互"]
B -->|"lark-cli"| C["飞书通知卡片"]
C -->|"点击开始学习"| D["Callback Server"]
end
subgraph S3["学习流水线"]
D -->|"Step 1"| E["gemini_notes.py"]
end
style A fill:#ff6b6b,color:#fff
style C fill:#3b82f6,color:#fff
</pre>
```

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Listing every module equally | Challenges are the hero; architecture is supporting context |
| Generic descriptions like "handles state" | Be specific: "Synchronized real-time state across 12 components using Zustand with WebSocket optimistic updates" |
| Showing 50+ lines of code | Cut to 10-20 lines, add comments on key lines |
| No measurable results | Every challenge needs a concrete outcome with numbers |
| Skipping user confirmation | Always present candidate challenges and wait for approval |
| Flat visual hierarchy | Use size, color, and spacing to guide the eye: title > problem > solution > code > result |
| Mermaid indented inside `<pre>` | All Mermaid content must start at column 0 — no leading spaces |
| Mermaid bare CJK subgraph labels | Use `subgraph S1["中文标签"]` with explicit ID and double-quoted label |
| Mermaid bare CJK node/edge labels | Use `A["中文节点"]` and `A -->|"中文标签"| B` with double quotes |
| Using `startOnLoad: true` in Mermaid v10+ | Use `startOnLoad: false` + `mermaid.run({ querySelector: '.mermaid' })` |