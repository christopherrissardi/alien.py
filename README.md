<div align="center">

# 👽 Alien.py

**Archived Discord.py utility bot (originally started in 2021) featuring public API lookups, generators, and server utility commands.**

[![Language: Python](https://img.shields.io/badge/Language-Python%203-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Framework: discord.py](https://img.shields.io/badge/discord.py-1.7.3-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discordpy.readthedocs.io/)
[![Status: Archived](https://img.shields.io/badge/Status-Archived-lightgrey?style=for-the-badge)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

[Overview](#-overview) • [Features](#-features) • [Commands](#-commands) • [Installation](#-installation) • [License](#-license)

</div>

---

> [!NOTE]
> **Project Status:** **Alien.py** is a historical/archived project originally started in October 2021 and updated in June 2024 to fix Discord Intents and embed footers. Its modular successor is [**Whois Alien Bot**](https://github.com/christopherrissardi/whois-alien-bot). Some third-party public APIs referenced in `apis.json` may no longer be active.

---

## 📖 Overview

**Alien.py** is a prefix-based (`.`) Discord bot built with `discord.py` and `requests`. It was created as an early learning project to integrate public REST APIs into Discord embeds, alongside utility commands like ping, translation, suggestions, and test data generation.

---

## ✨ Features

| Feature | Description |
| :--- | :--- |
| **🔌 Public API Integration** | Reads endpoint configurations from `apis.json` and formats responses into Discord embeds |
| **🛠️ Utility Commands** | Includes `.ajuda`, `.infobot`, `.ping`, `.traduzir`, `.sugestao`, and `.gerador` |
| **☁️ Heroku-Ready** | Includes a `Procfile` and `requirements.txt` for simple PaaS deployment |

---

## 📂 Project Structure

```text
alien.py/
├── apis.json           # Public API endpoint definitions
├── main.py             # Bot entry point, intents, and command handlers
├── Procfile            # Process declaration for deployment
├── requirements.txt    # Python dependencies (discord~=1.7.3, requests~=2.26.0)
├── LICENSE             # MIT License
└── README.md           # Project documentation
```

---

## 🚀 Installation & Usage

### 1. Clone the repository
```bash
git clone https://github.com/christopherrissardi/alien.py.git
cd alien.py
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Configure & Run
Add your Discord bot token in `main.py` and run:
```bash
python main.py
```

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

<div align="center">

Made with ☕ by [**Christopher Rissardi**](https://github.com/christopherrissardi)

</div>