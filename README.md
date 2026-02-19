# 🤖 RIFT - Autonomous DevOps Agent

An intelligent AI-powered agent that autonomously fixes failing tests in GitHub repositories.

## 🚀 Features

- 🔍 **Auto Repository Analysis** - Clones and analyzes any GitHub repository
- 🧪 **Intelligent Test Discovery** - Automatically finds all test files across languages
- 🤖 **AI-Powered Fixes** - Generates targeted fixes using LLM
- 🔄 **Iterative Healing** - Keeps fixing until all tests pass
- 📊 **Live Dashboard** - Real-time monitoring via React UI
- 🔐 **Multi-Language Support** - Python, Node.js, Go, Java

## 🏗️ Architecture

```
┌─────────────────┐
│  React Dashboard│
│   (Port 3000)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  FastAPI Backend│
│   (Port 8000)   │
└────────┬────────┘
         │
    ┌────┴────┐
    ▼         ▼
┌────────┐ ┌──────────┐
│ Agent  │ │   AI     │
│Pipeline│ │ Engine   │
└────────┘ └──────────┘
```

## 🛠️ Tech Stack

- **Backend**: Python 3.11+, FastAPI, SQLAlchemy
- **Frontend**: React 18, TypeScript, Tailwind CSS
- **AI**: OpenAI GPT-4 / Anthropic Claude
- **Database**: PostgreSQL
- **Cache**: Redis
- **Task Queue**: Celery

## 📦 Quick Start

### Prerequisites

- Python 3.11+
- Node.js 18+
- Docker & Docker Compose
- Git

### Installation

```bash
# Clone repository
git clone https://github.com/priymavani/rift.git
cd rift

# Backend setup
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt

# Frontend setup
cd frontend
npm install
cd ..

# Environment setup
cp .env.example .env
# Edit .env with your API keys

# Start services
docker-compose up -d

# Run backend
uvicorn backend.main:app --reload --port 8000

# Run frontend (in another terminal)
cd frontend
npm run dev
```

### Access the Application

- **Dashboard**: http://localhost:3000
- **API Docs**: http://localhost:8000/docs
- **API Health**: http://localhost:8000/health

## 🎯 Usage

1. Open dashboard at http://localhost:3000
2. Enter GitHub repository URL
3. Enter your team name and leader name
4. Click "Run Agent"
5. Watch as the agent:
   - Clones the repository
   - Discovers all tests
   - Runs tests and identifies failures
   - Generates AI-powered fixes
   - Commits with `[AI-AGENT]` prefix
   - Iterates until all tests pass

## 🔑 Environment Variables

```env
# AI Provider
OPENAI_API_KEY=your_openai_key
# or
ANTHROPIC_API_KEY=your_anthropic_key

# GitHub
GITHUB_TOKEN=your_github_token

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/rift

# Redis
REDIS_URL=redis://localhost:6379/0
```

## 📁 Project Structure

```
rift/
├── backend/
│   ├── agent/              # Autonomous agent logic
│   ├── ai/                 # LLM integration
│   ├── api/                # FastAPI routes
│   ├── core/               # Core utilities
│   ├── models/             # Database models
│   └── main.py             # App entry point
├── frontend/
│   ├── src/
│   │   ├── components/     # React components
│   │   ├── pages/          # Page components
│   │   ├── services/       # API services
│   │   └── App.tsx         # Main app
│   └── package.json
├── tests/
├── docker-compose.yml
├── requirements.txt
└��─ README.md
```

## 🧪 Testing

```bash
# Backend tests
pytest tests/

# Frontend tests
cd frontend && npm test
```

## 📊 Monitoring

- Agent runs are tracked in PostgreSQL
- Real-time updates via WebSocket
- Logs available in dashboard
- Metrics exported to Prometheus (optional)

## 🤝 Contributing

Contributions welcome! Please read CONTRIBUTING.md first.

## 📄 License

MIT License - see LICENSE file

## 👥 Team

Built with ❤️ by the RIFT team

---

**Ready to automate your DevOps? Let RIFT handle it! 🚀**
