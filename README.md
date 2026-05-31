# 🎬 Content Creation Agent

An open-source AI agent for short-form video content creation. Plug it into Claude + Notion and get a research-driven content engine that gets smarter with every post.

Built for creators making Instagram Reels, YouTube Shorts, and TikTok content.

## What It Does

```
You give it a topic → It researches the web → Builds a structured brief → Writes a script framework → Learns from your results
```

Three intelligence streams feed every piece of content:

| Stream | What It Does | How It Helps |
|---|---|---|
| 🔍 **Research** | Searches web for studies, case studies, stats | Every script is backed by real data |
| 📚 **Knowledge Base** | Stores references, competitor content, techniques | The engine learns your niche deeply over time |
| 📊 **Analytics** | Tracks performance patterns across your content | Future content is optimized by past results |

## Quick Start

### 1. Requirements
- [Claude](https://claude.ai) account (Pro recommended)
- [Notion](https://notion.so) workspace
- Notion MCP connected in Claude ([how to connect](https://docs.claude.com))

### 2. Setup
Copy the contents of [`AGENT.md`](./AGENT.md) into a Claude Project's system prompt, or paste it at the start of a conversation.

Then tell Claude:

```
I want to set up my content engine.
My niche is: [your niche]
My content pillars are: [3-5 subtopics]
My target audience is: [description]
My posting frequency is: [X per week]
```

Claude will create your Notion databases and you're ready to go.

### 3. Daily Usage

```
"research next"              → Researches your top-priority topic
"add-ideas [list]"           → Adds new topics to the pipeline
"add-reference [url]"        → Saves a reference to the knowledge base
"import-analytics"           → Feed in weekly performance data
"plan-week"                  → Get a suggested content schedule
"ask [anything]"             → Contextual answers from all your data
```

## How It Works

```
                         ┌──────────────────────┐
                         │  Published Content   │
                         │  (feedback loop)     │
                         └──────────┬───────────┘
                                    │
                                    ▼
┌────────┐   ┌──────────┐   ┌─────────────┐   ┌──────────┐   ┌─────────┐
│ Pick   │──▶│ Research │──▶│ Summary &   │──▶│ Creator  │──▶│ Publish │
│ Topic  │   │ the Web  │   │ Script      │   │ Scripts  │   │ via     │
│        │   │          │   │ Framework   │   │ & Films  │   │ Tracker │
└────────┘   └──────────┘   └──────┬──────┘   └──────────┘   └────┬────┘
                                   │                               │
                    ┌──────────────┤                               │
                    ▼              ▼                               │
           ┌──────────────┐ ┌────────────┐                        │
           │ 📚 Knowledge │ │ 📊 Analytics│◀───────────────────────┘
           │    Base      │ │    Log     │
           └──────┬───────┘ └─────┬──────┘
                  └───────┬───────┘
                          ▼
                  Feeds into next
                  content cycle
```

## Script Framework

Every piece follows: **Hook → Setup → Core Insight → Proof → Takeaway**

| Section | Duration | Purpose |
|---|---|---|
| 🪝 Hook | 0-3s | Stop the scroll — surprising stat, bold claim, or question |
| 🎯 Setup | 3-8s | The problem or misconception — create a knowledge gap |
| 🧠 Core Insight | 8-20s | The main principle — name it, explain the mechanism |
| 📊 Proof | 20-30s | Case study or study — make it concrete and believable |
| ✅ Takeaway | last 3-5s | One actionable thing the viewer walks away with |

## Notion Databases Created

| Database | Purpose |
|---|---|
| 📋 Content Pipeline | Master tracker — idea through to published with analytics |
| 📚 Knowledge Base | References, competitor analysis, techniques, style notes |
| 📊 Analytics Log | Weekly performance data and generated learnings |
| ⚙️ Engine Config | Your niche, pillars, audience, and voice settings |
| 🎙️ Brand Voice Guide | Tone, vocabulary, frameworks, do's and don'ts |

## Full Documentation

See [`AGENT.md`](./AGENT.md) for:
- Complete Notion database schemas
- All workflow definitions (step-by-step)
- Configuration options
- Agent behavior rules
- Content framework details

## Extending the Agent

Common additions you can build:
- **Carousel / Thread frameworks** alongside the short-form script structure
- **`competitor-audit` workflow** to systematically analyze competitor content
- **`trend-scan` workflow** to find trending topics in your niche
- **`repurpose [topic]` workflow** to turn one piece into multiple formats
- **Automated analytics** via Instagram Graph API or YouTube Data API

See the Contributing section in `AGENT.md` for the workflow pattern to follow.

## License

MIT

## Credits

Built with [Claude](https://claude.ai) + [Notion MCP](https://notion.so).
