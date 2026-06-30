# ⚽ BetTech ML Engine: Sistema Inteligente de Precificação e Análise de Odds

Este repositório contém a infraestrutura e a engenharia de dados orientada a **Machine Learning** e **Sistemas Multi-Agente** para análise preditiva, cálculo de Odds Justas (*Fair Odds*) e identificação de apostas com Valor Esperado Positivo (+EV).

## 🎯 Objetivo do Projeto

Criar um **assistente inteligente** que explica odds e apostas esportivas de forma didática, ajudando usuários a entenderem:
- Como funcionam as odds e suas conversões
- O conceito de Valor Esperado (EV)
- Estratégias inteligentes de apostas
- Erros comuns a evitar

## 📂 Estrutura do Repositório

```text
├── src/
│   ├── agents/           # Scripts individuais dos agentes (ver AGENTS.md)
│   │   ├── collector.py  # Agente de Web Scraping
│   │   ├── processor.py  # Processamento de dados e cálculo de features
│   │   ├── pricer.py     # Modelos de Machine Learning (XGBoost/Poisson)
│   │   └── analyst.py    # Validador de apostas +EV
│   ├── core/             # Lógicas matemáticas e estatísticas base
│   └── utils/            # Conexões com banco de dados e logs
├── knowledge/            # Base de conhecimento sobre apostas
│   ├── odds.md           # O que são odds, tipos e conversões
│   ├── valor-esperado.md # Conceito de EV e como calcular
│   ├── estrategias.md    # Estratégias básicas de apostas
│   ├── erros-comuns.md   # Erros frequentes a evitar
│   └── glossario.md      # Termos do mercado de apostas
├── skills/
│   └── explain-concept/  # Skill para explicar conceitos de apostas
├── data/                 # Armazenamento local de CSVs
├── notebooks/            # Jupyter Notebooks para estudos
├── AGENTS.md             # Documentação da arquitetura de agentes
└── README.md             # Este arquivo
```

## 🛠️ Tecnologias Utilizadas

- **Linguagem:** Python 3.13+
- **Coleta de Dados:** Playwright e BeautifulSoup4
- **Engenharia de Dados:** Pandas e NumPy
- **Machine Learning:** XGBoost, Scikit-learn, Scipy
- **Armazenamento:** SQLite ou PostgreSQL

## 📈 Modelos Matemáticos

1. **Distribuição de Poisson** - Previsão de placares
2. **XGBoost** - Classificação para probabilidade de resultados

## 🚀 Como Usar

1. Consulte a pasta `knowledge/` para informações sobre apostas
2. Use a skill `explain-concept` para explicar conceitos
3. Explore os agentes em `src/agents/` para entender o sistema

## 📚 Base de Conhecimento

A pasta `knowledge/` contém toda a base de informações sobre apostas esportivas, organizada para fácil consulta e atualização.

---

**Projeto:** BetTech ML Engine
**Foco:** Explicar odds e apostas de forma didática
**Público:** Todos que querem entender como funcionam as apostas esportivas