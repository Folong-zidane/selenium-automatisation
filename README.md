# 🤖 Orchestrateur d'IA

Orchestrateur automatisé pour interagir avec des services d'IA (Claude, ChatGPT, etc.) via Playwright.

## 🚀 Installation

```bash
# Cloner et installer
git clone <repo>
cd selenium
python -m venv venv
source venv/bin/activate  # Linux/Mac
# ou venv\Scripts\activate  # Windows

pip install -r requirements.txt
playwright install chromium
```

## ⚙️ Configuration

1. Copier `.env.example` vers `.env`
2. Configurer `config/accounts.json` avec vos comptes
3. Personnaliser `config/agents.json` selon vos besoins

## 🎯 Usage

```bash
# Lancement simple
python main.py

# Avec options
python app.py --provider claude --account default --headless
```

## 📁 Structure

```
src/
├── providers/          # Providers d'IA
├── core.py            # Logique centrale
├── orchestrator.py    # Orchestrateur principal
└── cli.py            # Interface CLI

config/               # Configuration
├── settings.json
├── providers.json
└── accounts.json
```

## 🔧 Développement

- Tests : `pytest tests/`
- Logs : `logs/orchestrator.log`
- Debug : `debug/`# selenium-automatisation
