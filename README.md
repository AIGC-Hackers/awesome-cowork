# Awesome Claude Cowork

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)

> A curated collection of resources, use cases, and community examples for **Claude Cowork** — Anthropic's agentic AI assistant for knowledge work.
>
> 关于 **Claude Cowork** 的资源、案例和社区示例精选集 — Anthropic 推出的知识工作 AI 代理助手。

---

## What is Cowork?

**Cowork** is a research preview feature from Anthropic that brings Claude Code's agentic capabilities to Claude Desktop for **non-technical users**. It allows Claude to directly access your local files, execute multi-step tasks, and produce professional outputs like spreadsheets and presentations — all without writing code.

> "Claude Code for the rest of your work" — Anthropic

**Key Differentiator**: Cowork isn't a chatbot. It's a worker. It can organize your files, create spreadsheets from photos, analyze your documents, and automate workflows you've been doing manually for years.

---

## Contents

- [Official Resources](#official-resources)
- [Core Features](#core-features)
- [User Cases & Examples](#user-cases--examples)
- [Skills & Integrations](#skills--integrations)
- [Articles & Reviews](#articles--reviews)
- [Community Discussions](#community-discussions)
- [Tips & Best Practices](#tips--best-practices)
- [Limitations & Roadmap](#limitations--roadmap)
- [Contributing](#contributing)

---

## Official Resources

### Documentation

| Resource | Description |
|----------|-------------|
| [Introducing Cowork](https://claude.com/blog/cowork-research-preview) | Official announcement blog post |
| [Getting Started Guide](https://support.claude.com/en/articles/13345190-getting-started-with-cowork) | Step-by-step setup instructions |
| [Cowork Tutorial](https://claude.com/resources/tutorials/claude-cowork-a-research-preview) | Official tutorial from Anthropic |
| [Using Skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude) | How to use Excel, PowerPoint, and other skills |
| [Create and Edit Files](https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude) | File creation capabilities |

### Requirements

| Requirement | Details |
|-------------|---------|
| **Subscription** | Claude Max ($100-$200/month) |
| **Platform** | macOS Desktop App only (Windows coming soon) |
| **Connection** | Active internet required |
| **App State** | Must remain open during tasks |

---

## Core Features

### File System Access
- Read, edit, and create files in designated folders
- Sandboxed environment (uses Apple VZVirtualMachine)
- Only accesses folders you explicitly grant permission to

### Multi-Step Task Execution
- Breaks complex work into subtasks
- Coordinates parallel workstreams
- Works like leaving messages for a coworker

### Professional Outputs
- Excel spreadsheets with formulas, VLOOKUP, conditional formatting
- PowerPoint presentations from notes/transcripts
- Word documents and PDFs
- Formatted reports and data analysis

### Integrations
- **Claude in Chrome** — Browser automation for web-based tasks
- **Connectors** — Asana, Notion, Canva, Linear, Gmail
- **Skills** — Excel, PowerPoint, Word, PDF creation

---

## User Cases & Examples

> 💡 **Most valuable section** — Real-world examples from the community

### Official Examples from Anthropic

| Use Case | Description |
|----------|-------------|
| 📁 **File Organization** | Reorganize cluttered downloads folder by sorting and intelligently renaming each file |
| 🧾 **Expense Tracking** | Generate a spreadsheet of expenses from a collection of receipt screenshots |
| 📝 **Report Drafting** | Produce a first draft of a report from scattered notes across multiple documents |
| 🌐 **Web Research** | Vacation research, combining web searches with local notes |
| 📊 **Slide Decks** | Building PowerPoint presentations from rough notes |
| 📧 **Email Management** | Cleaning up email, drafting responses |
| 🔔 **Subscription Management** | Cancelling unused subscriptions |
| 📸 **Photo Recovery** | Recovering wedding photos from a hard drive |
| 🌱 **Plant Monitoring** | Monitoring plant growth with photos |

### Community Examples

#### Simon Willison — Blog Draft Analysis
> **Task**: "Look at my drafts that were started within the last three months and then check that I didn't publish them on simonwillison.net using a search against content on that site and then suggest the ones that are most close to being ready."
>
> **Result**: Found 46 draft files, conducted 44 web searches, and recommended 3 pieces ready for publication.
>
> [Read full review](https://simonwillison.net/2026/Jan/12/claude-cowork/)

#### Lenny Rachitsky — Podcast Analysis
> **Task**: Analyze 320 podcast transcripts to identify the 10 most important skills for thriving in the age of AI.
>
> **Result**: Extracted key themes including "Taste and judgment" as the top skill when AI generates unlimited options.
>
> [See Twitter thread](https://x.com/lennysan/status/2010884315794849901)

#### Lydia Hallie — File Editing with FFmpeg
> **Use Case**: Describe what file you're looking for (e.g., "a video with a squirrel") and run ffmpeg based on simple instructions, even without video editing experience.
>
> [See Twitter post](https://x.com/lydiahallie/status/2010872290918207626)

#### Claire Vo — Knowledge Work Tasks
> **Review**: "Claude Code for non-technical tasks or knowledge work — basically local Claude Code with macOS integration."
>
> [See full review](https://x.com/clairevo/status/2010840585184170094)

### Task Categories

#### Data & Analysis
- 📊 Cross-tabulation and outlier detection on datasets
- 📈 Time-series analysis on local data files
- 💰 Financial modeling with scenario analysis
- 📋 Budget templates with variance calculations

#### Document Processing
- 📄 Transform PDFs into PowerPoint slides
- 📝 Convert meeting notes into formatted documents
- 🧾 Organize invoices into spreadsheets with calculations
- 📑 Synthesize research from multiple sources

#### File Management
- 🗂️ Sort hundreds of files by type and date
- 🏷️ Intelligent file renaming based on content
- 🔍 Find and organize specific file types
- 💾 Cross-reference local files with online content

#### Creative & Productivity
- 🎨 Generate presentations from rough outlines
- ✍️ Draft content from scattered notes
- 📧 Email analysis and response drafting
- 🔄 Workflow automation

---

## Skills & Integrations

### Built-in Skills

| Skill | Format | Capabilities |
|-------|--------|--------------|
| **Excel** | .xlsx | Create spreadsheets, formulas, VLOOKUP, pivot tables, conditional formatting |
| **PowerPoint** | .pptx | Create/edit presentations, charts, layouts |
| **Word** | .docx | Create/edit documents, formatting, tables |
| **PDF** | .pdf | Generate PDF documents |

### Connectors

| Connector | Use Cases |
|-----------|-----------|
| **Gmail** | Send analysis results, email reports |
| **Canva** | Design integration |
| **Notion** | Sync notes and documents |
| **Asana** | Task management |
| **Linear** | Project tracking |

### Browser Integration

With **Claude in Chrome** installed, Cowork can:
- Navigate websites to gather information
- Complete tasks requiring internet access
- Combine web research with local file work

---

## Articles & Reviews

### News Coverage

| Source | Title | Link |
|--------|-------|------|
| **TechCrunch** | Anthropic's new Cowork tool offers Claude Code without the code | [Read](https://techcrunch.com/2026/01/12/anthropics-new-cowork-tool-offers-claude-code-without-the-code/) |
| **VentureBeat** | Anthropic launches Cowork, a Claude Desktop agent that works in your files | [Read](https://venturebeat.com/technology/anthropic-launches-cowork-a-claude-desktop-agent-that-works-in-your-files-no) |
| **Inc.** | Anthropic Just Launched a Feature That Turns the Claude App Into a Virtual Co-Worker | [Read](https://www.inc.com/ben-sherry/anthropic-just-launched-a-feature-that-turns-the-claude-app-into-a-virtual-coworker/91286938) |
| **Engadget** | Anthropic made a version of its coding AI for regular people | [Read](https://www.engadget.com/ai/anthropic-made-a-version-of-its-coding-ai-for-regular-people-193000363.html) |
| **SiliconANGLE** | Anthropic's Cowork is a more accessible version of Claude Code | [Read](https://siliconangle.com/2026/01/12/anthropics-cowork-accessible-version-claude-code/) |
| **eWeek** | Anthropic Just Turned Claude Code Into Cowork — and It's Not Just for Coders | [Read](https://www.eweek.com/news/anthropic-launches-cowork-desktop-agent-neuron/) |
| **IBTimes** | Claude Cowork Is Here — And It's Automating Everything | [Read](https://www.ibtimes.co.uk/claude-cowork-explained-how-it-automates-work-why-it-matters-1770418) |

### In-Depth Reviews

| Author | Title | Link |
|--------|-------|------|
| **Simon Willison** | First impressions of Claude Cowork, Anthropic's general agent | [Read](https://simonwillison.net/2026/Jan/12/claude-cowork/) |
| **The Neuron** | Claude Cowork = "Claude Code" for normies | [Read](https://www.theneurondaily.com/p/breaking-claude-cowork-claude-code-for-normies) |
| **The Neuron** | Claude Cowork, Explained: Everything to Know | [Read](https://www.theneuron.ai/explainer-articles/claude-cowork-explained-everything-to-know-about-anthropics-answer-to-claude-code-for-normies) |
| **Nicola Sahar (Medium)** | How to 10x your productivity with Claude Cowork | [Read](https://medium.com/@nicola.sahar/dont-fall-behind-how-to-10x-your-productivity-with-claude-cowork-841dbdda4766) |
| **Coding Nexus (Medium)** | Claude Cowork: Claude Code for the Rest of Your Work | [Read](https://medium.com/coding-nexus/claude-cowork-claude-code-for-the-rest-of-your-work-961d88478987) |
| **DEV Community** | Cowork: Claude Code for the Rest of Your Work | [Read](https://dev.to/sivarampg/cowork-claude-code-for-the-rest-of-your-work-3hjp) |

---

## Community Discussions

### Twitter/X Highlights

| User | Comment | Link |
|------|---------|------|
| **@gavinpurcell** | "Claude Cowork is one of the smartest AI tool roll-outs I've seen to date." | [View](https://x.com/gavinpurcell/status/2010800902442271006) |
| **@danshipper** | "BREAKING NEWS! Claude Cowork—it's Claude Code for non-technical people" | [View](https://x.com/danshipper/status/2010798228548247795) |
| **@simonw** | "Wrote up my first impressions of Claude Cowork, Anthropic's new general purpose agent" | [View](https://x.com/simonw/status/2010831855730245901) |
| **@lennysan** | "I asked Claude Cowork to identify the 10 most important skills... Impressed with the results." | [View](https://x.com/lennysan/status/2010884315794849901) |
| **@lydiahallie** | "Claude Cowork is also super useful for editing files" | [View](https://x.com/lydiahallie/status/2010872290918207626) |
| **@clairevo** | "I spent some time with Claude Cowork and this is what I honestly think" | [View](https://x.com/clairevo/status/2010840585184170094) |

---

## Tips & Best Practices

### Getting Started

1. **Start with a designated folder** — Create a specific folder for Cowork to access
2. **Be specific in your requests** — Detailed instructions yield better results
3. **Batch related work** — Group similar tasks into single sessions
4. **Keep the app open** — Tasks stop if you close Claude Desktop

### Token Optimization

- Cowork consumes significantly more tokens than standard chat
- Reserve Cowork for complex, multi-step tasks requiring file access
- Use regular Chat mode for quick questions

### Security

- Claude only accesses folders you explicitly grant permission to
- Files are sandboxed in a containerized Linux environment
- Review Claude's plan before authorizing significant actions

### Pro Tips

> 💡 "If you're on a Mac, try asking Cowork to identify and stop whatever is making my fans spin so loud."

> 💡 "Start simple: Ask it to rename 50 messy PDFs in your downloads folder."

> 💡 "Pair Cowork with Claude in Chrome for tasks requiring both local files and web access."

---

## Limitations & Roadmap

### Current Limitations

| Limitation | Details |
|------------|---------|
| **Platform** | macOS only (no Windows/web/mobile) |
| **Subscription** | Max plan required ($100-200/month) |
| **Projects** | No project integration |
| **Memory** | No cross-session memory |
| **Sharing** | Cannot share sessions |
| **Persistence** | Tasks stop if app closes |
| **Sync** | No cross-device sync |

### Roadmap (Announced)

- ✅ Research preview released (Jan 2026)
- 🔜 Cross-device sync
- 🔜 Windows support
- 🔜 Waitlist for non-Max subscribers

---

## Technical Details

### How It Works

Cowork is Claude Code wrapped in a user-friendly interface with:
- **VZVirtualMachine** (Apple Virtualization Framework)
- Custom Linux root filesystem
- Sandboxed file access
- Containerized environment

### Architecture

```
┌─────────────────────────────────────┐
│     Claude Desktop App (macOS)      │
├─────────────────────────────────────┤
│           Cowork Interface          │
├─────────────────────────────────────┤
│    VZVirtualMachine (Sandbox)       │
├─────────────────────────────────────┤
│     Custom Linux Filesystem         │
├─────────────────────────────────────┤
│   Mounted User Folder (Read/Write)  │
└─────────────────────────────────────┘
```

---

## Contributing

We welcome contributions! Please help us collect more:

- 🎯 **User Cases** — Share your Cowork workflows and results
- 📝 **Tutorials** — Write guides for specific use cases
- 💡 **Tips** — Share productivity hacks and best practices
- 🔗 **Resources** — Link to helpful articles and discussions

### How to Contribute

1. Fork this repository
2. Add your content in the appropriate section
3. Create a pull request with a clear description

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this work.

---

<p align="center">
  <sub>Made with ❤️ by the community for <a href="https://claude.com">Claude</a> users</sub>
</p>
