# Social Participation Dashboard

## Project overview

Brazilian public participation channels and institutions.

## Research or development question

How are participation mechanisms distributed across jurisdictions?

## Objectives and proposed methodology

Inventory councils, hearings and ombudsman channels with consistent definitions and coverage metadata.

## Data and evidence

Source versions, access conditions, variable definitions and provenance must be recorded before analytical claims are made.

## Repository structure

The local laboratory baseline reserves `data/`, `src/`, `notebooks/`, `scripts/`, `tests/`, `docs/` and `reports/`. Existing project-specific directories may coexist. Empty directories may not appear in Git.

## Reproducibility and limitations

Execution instructions, dependencies, data availability and validation results require confirmation against the selected code revision. No new results or verified execution are claimed by this documentation update.

## Project status

Documented project scope — implementation and reproducibility not independently verified in this editorial pass.

## Licensing

Consult the applicable repository license and third-party data terms; this README grants no additional rights.

---

## Historical project documentation

The following material reproduces the previously published README in its original language. It records historical project descriptions, methods, reported results and execution instructions, not a new validation. Where it conflicts with the current overview, the discrepancy remains open for project-level review. Historical claims, links, commands and dependencies have not been independently verified.

# 🗣️ Painel de Participação Social  
Dashboard interativo sobre os principais **canais de participação popular** no Brasil, incluindo ouvidorias, conselhos de políticas públicas, audiências públicas e outras formas de escuta ativa da sociedade.

---

## 🎯 Objetivo  
- 🔎 Mapear os instrumentos de participação social disponíveis em nível municipal, estadual e federal;  
- 📊 Visualizar a presença e o funcionamento desses canais nas diferentes regiões;  
- 🤝 Fortalecer o debate sobre transparência, escuta pública e engajamento cívico.

---

## 🧰 Tecnologias e Ferramentas  
- 🐍 Python (Pandas, Plotly, Dash, Streamlit)  
- 📈 Jupyter Notebooks  
- 🗂️ Dados de Ouvidorias, SICONV, conselhos municipais/estaduais  
- 🧩 Git e GitHub  
- 🌐 APIs e dados abertos do Governo Federal  

---

## 📁 Estrutura do Projeto painel-participacao-social/

├── data/ # Dados brutos e tratados

├── notebooks/ # Notebooks de análise exploratória

├── src/ # Scripts e funções auxiliares

├── preprocessing/ # Limpeza e preparação de dados

├── outputs/ # Gráficos, relatórios e visualizações

├── analise/ # Interpretações e insights

├── docs/ # Documentação complementar

├── tests/ # Testes do código

├── README.md # Este arquivo

├── requirements.txt # Dependências do projeto

├── .gitignore # Arquivos a ignorar

└── LICENSE # Licença do projeto


---

## 📊 Fontes de Dados  
- 📮 Ouvidorias públicas (Plataforma Fala.BR)  
- 🗳️ Dados de Conselhos Municipais e Estaduais  
- 📑 SICONV – Sistema de Convênios  
- 📚 Dados Abertos – Governo Federal e estados  

---

## 🔍 Possíveis Perguntas de Pesquisa  
- 🏛️ Quais municípios possuem canais estruturados de participação social?  
- 📢 Qual é a presença e frequência de audiências públicas?  
- 🧭 Existem desigualdades regionais no acesso a esses mecanismos?  
- 📬 Como os cidadãos utilizam os canais de ouvidoria?

---

## 📌 Status do Projeto  
🟢 Em desenvolvimento

---

## 📄 Licença  
Este projeto está licenciado sob os termos da **MIT License**.
