
# Claude — The AI That Runs Your Work While You Sleep

You open a tool. You type a prompt. You get an answer. That's the version of AI most people are still using.

Meanwhile, some teams have Claude checking their inbox at 7 AM, filing a research digest by 8, reviewing a GitHub PR by 9, and drafting a campaign brief before lunch — without a single manual prompt.

This README is for the second group. Or for anyone who wants to get there.

---

## What's in Here

This guide covers the major capability updates in Claude and how to put them to work, without the jargon.

- [The Three-Layer Model](#the-three-layer-model)
- [Connectors](#connectors)
- [Skills](#skills)
- [Plugins](#plugins)
- [Scheduled Tasks](#scheduled-tasks)
- [Claude Code](#claude-code)
- [Claude in External Apps](#claude-in-external-apps)
- [MCP — What It Is and Why It Matters](#mcp)

---

## The Three-Layer Model

Before jumping into features, it helps to understand how everything fits together.

**Connectors** are the foundation. They give Claude access to the tools you already use — Gmail, Google Calendar, Slack, Figma, Canva, HubSpot, Stripe, and many more. Think of them as permissions: once connected, Claude can read, act on, and update data inside those applications.

**Skills** sit on top of connectors. A skill is a documented set of instructions — essentially a standing procedure for Claude to follow. Example: *"Every morning, check Gmail for meeting requests, cross-reference Google Calendar, and block the appropriate times."* That's a skill.

**Plugins** bundle multiple skills together for a specific function or team. A marketing plugin might combine a campaign planner, brand voice checker, and performance report generator into one cohesive unit. A legal plugin might handle NDA review, compliance checks, and contract drafting workflows.

These three layers together mean Claude isn't just answering questions — it's operating.

---

## Connectors

**What they are:** Authenticated integrations between Claude and your existing tools.

**How to set them up:** Open the desktop app → Settings → Connectors → Browse. Categories include financial services, sales and marketing, design, development, communication, and data.

Notable integrations available today: Google Workspace, Slack, Notion, Canva, Figma, Miro, HubSpot, Stripe, Pitchbook, S&P Global, Zoom Info, GitHub, and more.

Adding a connector is straightforward — click connect, authenticate with the app, done. Claude can then access and act within that application without you switching tabs.

---

## Skills

**What they are:** Reusable instruction sets. The closest analogy is an SOP (Standard Operating Procedure) that Claude follows every time you invoke it.

**How to create one:** Go to Customize in the sidebar → Skills → Add → Create with Claude. Claude walks you through it conversationally — no JSON or YAML required unless you want to write it yourself.

Skills created by Anthropic are available out of the box (algorithmic art, brand guidelines, doc authoring, internal comms, etc.). You can also import community-created skills from the web, or build your own from scratch.

A skill you create for your organization is portable — it can be used across other agent platforms, not just Claude.

---

## Plugins

**What they are:** Pre-packaged collections of skills and connectors, organized by department or use case.

**Available categories:** Productivity, sales, finance, legal, marketing, data, enterprise search, and more.

To install: go to the + icon in chat → Plugins → Browse → Install.

Each plugin comes with slash commands (e.g., `/brand-review`, `/campaign-plan`) that you can call directly from the prompt box. Anthropic-built plugins can be customized — add your company context, connect the specific tools your team uses, and share the modified plugin across your organization.

---

## Scheduled Tasks

This is where Claude starts working without you.

Go to the sidebar → Scheduled → New Task (or type `/schedule` in the prompt box). Define what you want Claude to do, when you want it done, and which skills and connectors to use.

Example use case: *"Every day at 10 AM, research the latest AI tools and industry news, compile a summary document, and draft an email to my inbox."*

Previously, automations like this required tools like Make or n8n. You had to build the pipeline yourself, wire up the integrations, and maintain it. Scheduled Tasks in Claude handles this natively — it's a meaningful reduction in setup overhead for recurring workflows.

---

## Claude Code

Claude Code is a separate product aimed at developers. It runs in your terminal (not just the desktop app) and can work directly inside IDEs like VS Code and Cursor.

**Key capabilities:**
- Generate, review, and refactor code from the command line
- Review GitHub pull requests
- Security scanning — scans your codebase for vulnerabilities, flags outdated packages, and suggests updates
- Remote control — start a session in the terminal, generate a QR code, and continue prompting from your phone. Useful when you've kicked off a long build and want to make changes without sitting at your desk.

The remote control and security scanning features are currently on the Max plan.

Claude Code also supports MCP server connections (more on that below), which allows it to pull in context from tools like Figma and convert designs directly into code.

---

## Claude in External Apps

Claude is available inside Microsoft Excel and PowerPoint via add-ins.

In **Excel**: connect the Claude add-in, describe what you need (financial models, sensitivity analyses, dashboards from raw data), and Claude builds the sheets. It asks clarifying questions before it starts, which tends to produce more accurate results.

In **PowerPoint**: same approach — describe a presentation, Claude generates the slides within the application.

In **Slack**: connect your Slack account as a connector and Claude can run research, generate reports, or surface information directly inside your workspace.

---

## MCP

MCP stands for Model Context Protocol. It's a standardized way to connect Claude to external tools and services — including third-party AI tools — so it can take actions beyond what's built into the platform natively.

If you're non-technical: MCP is what makes it possible for Claude to, say, pick up a design from Figma and convert it to code, or pull live data from a SaaS platform you've built yourself.

If you're a developer: MCP integration is available in Claude Code via `/mcp`. You can connect existing MCP servers or configure new ones through the Connectors settings.

---

## Getting Started — Recommended Order

1. Download the desktop app (faster and more capable than the browser version)
2. Connect your core tools: Gmail, Google Calendar, Slack
3. Install one plugin relevant to your work (marketing, legal, product — whatever fits)
4. Create one skill for a task you repeat weekly
5. Set up one scheduled task for something you currently do manually every day

Start small. Once you've seen it work on one workflow, extending it to others is straightforward.

---

## A Note on Where This Is Heading

The shift here isn't that AI is replacing roles. It's that the work of using AI well — setting up the right instructions, choosing what to automate, validating outputs — is becoming its own skill set. Teams that figure this out early will have a real operational advantage.

These tools still make mistakes. That's expected. The right frame is to learn them now, while they're imperfect, rather than wait until the margin for error is much smaller.

---

*Based on the Claude ecosystem as of the Opus 4.6 release cycle.*
