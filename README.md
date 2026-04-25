# Orion-SkyNet

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)

> **AI-powered PR orchestration pipeline that transforms how engineering teams handle code review, refactoring, and quality assurance.**

Hey there! I'm **Minh Trần** — a software engineer who got tired of watching PRs sit in review for days while context-switching killed team velocity. So I built Orion-SkyNet: a multi-agent system that processes pull requests end-to-end, from initial analysis to final approval, in a fraction of the time.

The name? Orion is my favorite constellation, and SkyNet... well, let's just say this one is firmly on humanity's side. 😄

---

## 🏗️ Architecture: The 5-Agent Pipeline

Orion-SkyNet orchestrates five specialized AI agents, each handling a distinct phase of the PR lifecycle:

```
PR Received
    │
    ▼
┌─────────┐     ┌───────────┐     ┌─────────┐     ┌─────────┐     ┌──────────┐
│  Scout   │────▶│ Refactor  │────▶│  Test   │────▶│  Perf   │────▶│ Reviewer │
│          │     │           │     │         │     │         │     │          │
│ Analyze  │     │ Transform │     │ Generate│     │ Bench-  │     │ Final    │
│ Structure│     │ & Clean   │     │ & Run   │     │ mark    │     │ Review   │
└─────────┘     └───────────┘     └─────────┘     └─────────┘     └──────────┘
```

| Agent | Role | What It Does |
|-------|------|-------------|
| **Scout** | 🔍 Analysis | Parses PR structure, identifies changed files, detects dependency graphs, flags potential issues (N+1 queries, security concerns, etc.) |
| **Refactor** | 🔧 Transformation | Applies code transformations, extracts service classes, resolves anti-patterns, improves code organization |
| **Test** | 🧪 Quality | Generates unit and integration tests, runs them, measures coverage against thresholds |
| **Perf** | ⚡ Performance | Runs benchmarks, measures latency/memory improvements, compares against baselines |
| **Reviewer** | 📋 Approval | Performs final holistic code review, checks all agent outputs, makes merge decision |

---

## 📊 Impact Metrics (30-Day Period)

| Metric | Value |
|--------|-------|
| **PRs Processed** | 2,800+ |
| **Engineering Hours Saved** | 1,200+ |
| **Merge Time Reduction** | 6h → 1.5h (75% faster) |
| **Defect Rate Reduction** | -40% |
| **Total Tokens Consumed** | 211,350,000 |
| **Total Cost** | $4,227.00 |
| **Avg Daily Tokens** | ~19.7M |
| **Peak Daily Tokens** | 22.3M |

### Token Consumption Dashboard

![Grafana Dashboard](Orion_Grafana_Dashboard.png)

### 30-Day Usage Report

![30-Day Bill](Orion_30day_Bill.png)

### Sample Processing Log

![Terminal Log](Orion_Terminal_Log.png)

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10 or higher
- API keys for OpenAI and/or Anthropic

### Installation

```bash
# Clone the repository
git clone https://github.com/minhttn301/orion-skynet.git
cd orion-skynet

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env
# Edit .env with your API keys
```

### Configuration

Create a `.env` file with the following:

```env
OPENAI_API_KEY=your_openai_key_here
ANTHROPIC_API_KEY=your_anthropic_key_here
ORION_MODEL_PRIMARY=gpt-4o
ORION_MODEL_SECONDARY=claude-3-5-sonnet-20241022
ORION_TOKEN_DAILY_LIMIT=25000000
```

### Usage

```bash
# Process a single PR
python orchestrator.py --pr 3124

# Run in daemon mode (watch for new PRs)
python orchestrator.py --daemon

# View processing history
python orchestrator.py --history
```

---

## 🗺️ Roadmap

### Phase 1: Foundation (Completed ✅)
- [x] Core 5-agent pipeline
- [x] PR analysis and refactoring
- [x] Automated test generation
- [x] Performance benchmarking
- [x] Grafana dashboard integration

### Phase 2: MiMo Integration (In Progress 🔄)
- [ ] Integrate Xiaomi MiMo model for cost-efficient inference
- [ ] Orbit 100T Token Grant utilization
- [ ] Hybrid routing: MiMo for routine tasks, GPT-4/Claude for complex analysis
- [ ] Token optimization with MiMo's efficient architecture

### Phase 3: Scale (Planned 📋)
- [ ] Multi-repository support
- [ ] Slack/Teams integration for real-time notifications
- [ ] Custom agent plugins
- [ ] Self-hosted deployment option

---

## 📁 Project Structure

```
orion-skynet/
├── README.md              # This file
├── orchestrator.py        # Main orchestration engine
├── requirements.txt       # Python dependencies
├── IMPACT.md              # Detailed impact analysis
├── .gitignore             # Git ignore rules
├── sample_logs/
│   └── pr_3124.log        # Sample processing log
├── Orion_30day_Bill.png   # 30-day usage report
├── Orion_Terminal_Log.png # Terminal processing visualization
└── Orion_Grafana_Dashboard.png  # Token consumption dashboard
```

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 📬 Contact

**Minh Trần**
- Email: minhttn301@gmail.com
- GitHub: [@minhttn301](https://github.com/minhttn301)

---

*Built with ❤️ and way too much coffee. Powered by AI agents that actually work.*
  
