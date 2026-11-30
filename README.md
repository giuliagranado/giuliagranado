<div align="right">

🇧🇷 Português | [🇺🇸 English](README.en.md)

</div>

<h1 align="center">Oi, eu sou a Giulia Granado 👋</h1>
<h3 align="center">Ciência de Dados, BI & IA Aplicada | Python, SQL, Power BI & MCP</h3>

- 🔎 Estudante do 4º semestre de **Ciência de Dados (FATEC Rubens Lara — Santos)**, técnica em Desenvolvimento de Sistemas e pesquisadora bolsista **PIBICT (CEETEPS)**
- 🎯 Busco estágio em **Análise de Dados, Business Intelligence (BI), Ciência de Dados ou IA Aplicada**
- 🌱 Construindo projetos ponta a ponta com **Python, SQL, Power BI (DAX/Star Schema), R, Modelagem Estocástica e Agentes de IA (Protocolo MCP)**
- 🏆 Destaques: **Bolsista IC PIBICT (Porto de Santos)**, **Finalista do PortoHack Santos 2026**, **3º lugar regional na INTERFATECS 2026**, autora do **EchoFlow** e inglês fluente (**CNA Master**)
- 📫 Contato: **giulia.granado@gmail.com**
- 📄 Saiba mais: [LinkedIn](https://www.linkedin.com/in/giuliagranado)

---

<h3 align="left">Conecte-se comigo:</h3>
<p align="left">
  <a href="https://www.linkedin.com/in/giuliagranado" target="_blank">
    <img align="center" src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/linked-in-alt.svg" alt="giulia granado" height="30" width="40" />
  </a>
</p>

<h3 align="left">Linguagens e Ferramentas:</h3>
<p align="left">
  <a href="https://www.python.org" target="_blank" rel="noreferrer">
    <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" alt="python" width="40" height="40"/>
  </a>
  <a href="https://www.r-project.org/" target="_blank" rel="noreferrer">
    <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/r/r-original.svg" alt="r" width="40" height="40"/>
  </a>
  <a href="https://www.mysql.com/" target="_blank" rel="noreferrer">
    <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mysql/mysql-original-wordmark.svg" alt="mysql" width="40" height="40"/>
  </a>
  <a href="https://pandas.pydata.org/" target="_blank" rel="noreferrer">
    <img src="https://raw.githubusercontent.com/devicons/devicon/2ae2a900d2f041da66e950e4d48052658d850630/icons/pandas/pandas-original.svg" alt="pandas" width="40" height="40"/>
  </a>
  <a href="https://scikit-learn.org/" target="_blank" rel="noreferrer">
    <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/scikitlearn/scikitlearn-original.svg" alt="scikit-learn" width="40" height="40"/>
  </a>
  <a href="https://jupyter.org/" target="_blank" rel="noreferrer">
    <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/jupyter/jupyter-original-wordmark.svg" alt="jupyter" width="40" height="40"/>
  </a>
  <a href="https://fastapi.tiangolo.com/" target="_blank" rel="noreferrer">
    <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/fastapi/fastapi-original.svg" alt="fastapi" width="40" height="40"/>
  </a>
  <a href="https://www.typescriptlang.org/" target="_blank" rel="noreferrer">
    <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/typescript/typescript-original.svg" alt="typescript" width="40" height="40"/>
  </a>
  <a href="https://git-scm.com/" target="_blank" rel="noreferrer">
    <img src="https://www.vectorlogo.zone/logos/git-scm/git-scm-icon.svg" alt="git" width="40" height="40"/>
  </a>
  <a href="https://www.w3.org/html/" target="_blank" rel="noreferrer">
    <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/html5/html5-original-wordmark.svg" alt="html5" width="40" height="40"/>
  </a>
  <a href="https://www.w3schools.com/css/" target="_blank" rel="noreferrer">
    <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/css3/css3-original-wordmark.svg" alt="css3" width="40" height="40"/>
  </a>
</p>

**Também uso:** Power BI (DAX, modelagem Star Schema, Power Query M), Excel Avançado, NumPy, Matplotlib, Seaborn, Pytest, Protocolo MCP e AWS IA (em andamento)

---

## 🌟 Projetos em destaque

### ⚓ [Iniciação Científica (PIBICT) — Cadeias de Markov no Porto de Santos](https://github.com/giuliagranado/Markov-chains) *(Em andamento • Bolsa CEETEPS)*

Pesquisa individual de Iniciação Científica (FATEC Rubens Lara) que combina **Cadeias de Markov e Teoria de Filas** para modelar o tempo de espera de navios para atracação no Porto de Santos e antecipar cenários de congestionamento no curto prazo (1 a 3 semanas).

- **Base real da ANTAQ:** **4.762 atracações** em ~**35 terminais públicos** (jan/2024–dez/2025, **105 semanas contínuas**), reindexadas pela data de chegada do navio.
- **Estatística robusta:** análise de outliers em distribuição assimétrica pela **regra de Tukey ajustada pelo *medcouple*** e discretização em **5 estados operacionais (`s0`–`s4`)**.
- **Pipeline em Python já implementado:** cálculo da **matriz de transição de probabilidades ($P$)** e **teste de permutação (10.000 embaralhamentos)** para verificar a propriedade de Markov de 1ª ordem.

**Tecnologias:** Python (`pandas`, `numpy`, `matplotlib`, `seaborn`), Processos Estocásticos, Teoria de Filas

---

### 🚢 [PortoHack-2026 — DataWave (Finalista)](https://github.com/giuliagranado/PortoHack-2026)

Solução finalista do **Porto Hack Santos 2026**. Prevê o risco de retenção de cargas no Porto de Santos, indica o melhor destino (cais ou retroporto) e audita o cadastro de produtos da DUIMP antes do desembaraço.

- Simulação de risco **Monte Carlo com 5.000 iterações**, estimando tempo de permanência e probabilidade de estouro do *free time*.
- Cálculo determinístico de *demurrage*, *detention* e do **dia de equilíbrio** entre cais e retroporto.
- Leitura de planilhas de despachantes (CSV, TSV, JSON) e auditoria de atributos NCM por agentes de IA via **MCP**.
- **46 testes automatizados** cobrindo 100% dos módulos determinísticos, schemas e API.

**Tecnologias:** Python, FastAPI, Pydantic, Pytest, Pandas, HTML/JS, MCP

<p align="center">
  <img src="https://raw.githubusercontent.com/giuliagranado/PortoHack-2026/main/resultadoFinal/prints/01_capa.png" alt="Página inicial do DataWave" width="48%" />
  <img src="https://raw.githubusercontent.com/giuliagranado/PortoHack-2026/main/resultadoFinal/prints/02_primeiraTela.png" alt="Tela de validação cadastral do DataWave" width="48%" />
</p>

---

### ⚡ [EchoFlow — Automação Desktop Híbrida & Auditável via MCP](https://github.com/giuliagranado/EchoFlow)

Agente local de automação desktop sob controle humano para **Windows** e **Ubuntu Wayland**, conectando agentes de IA via **MCP (Model Context Protocol)** a sistemas legados, planilhas e Power BI sem API aberta.

- Motor híbrido (**reativo via UIA3/código + deliberativo via visão local**) com replay resiliente e worker nativo Windows em **Rust (`v0.3.1`)**.
- **69 execuções auditadas** (65 sucessos), automação multi-app (CSV → Calc) e benchmark de construção/validação de **Power BI (`6/6`, `13/13` verificações PBIR)**.
- **Demo interativa:** [giuliagranado.github.io/EchoFlow](https://giuliagranado.github.io/EchoFlow/)

**Tecnologias:** TypeScript, MCP, Rust (DXGI/UIA3), PowerShell, Python, Ollama

<!-- TODO: adicionar prints do EchoFlow aqui quando estiverem prontos -->

---

### 🗺️ [Mapa do Crime na Baixada Santista](https://github.com/giuliagranado/Mapa-do-Crime_PI-1)

Pesquisa acadêmica sobre criminalidade nos 9 municípios da Baixada Santista (2017–2024). Um pipeline ETL paralelo em Python consolida mais de **99 planilhas oficiais da SSP-SP** em dashboards interativos no Power BI.

- Dois painéis: volume absoluto de ocorrências e **taxa por 100 mil habitantes** para comparação justa entre municípios de portes diferentes.
- Filtros por natureza do delito, cidade, mês e ano, com mapa regional.

**Tecnologias:** Python (Pandas, NumPy, `concurrent.futures`), SQL, Excel, Power BI

<p align="center">
  <img src="https://raw.githubusercontent.com/giuliagranado/Mapa-do-Crime_PI-1/main/dashboard/Fotodashboard.jpeg" alt="Dashboard do Mapa do Crime no Power BI" width="85%" />
</p>

---

## 📚 Mais projetos de Dados, BI & Pesquisa

- 👥 [**People-Analytics_Turnover-PowerBI**](https://github.com/giuliagranado/People-Analytics_Turnover-PowerBI): dashboard interativo de Headcount Ativo, % Turnover e Tenure (2021–2025) no agronegócio, com modelagem **Star Schema**, tabela calendário desacoplada e medidas em **DAX** (Power BI, Python, Excel)
- 🌱 [**cold-ironing-viabilidade-portos-brasil**](https://github.com/giuliagranado/cold-ironing-viabilidade-portos-brasil): estudo de viabilidade técnica e operacional de *Cold Ironing* (*Shore Power*) nos Portos de Santos e Suape com dados públicos portuários (apresentado no CNIT)
- 📋 [**PortoSantos_pi2**](https://github.com/giuliagranado/PortoSantos_pi2): pipeline ETL paralelo em Python para estimativa da emissão de poluentes navais no Porto de Santos (2020–2025) pelo modelo TRL e correlação de Pearson com faturamento (Python, `pdfplumber`, NumPy)
- 🔍 [**MotordeBusca_R**](https://github.com/giuliagranado/MotordeBusca_R): motor de busca construído do zero sobre artigos da Wikipédia com índice invertido, busca booleana (AND/OR), TF-IDF e ranqueamento **BM25** (R)
- 📚 [**book-recommender**](https://github.com/giuliagranado/book-recommender): recomendador literário por similaridade entre sinopses com **TF-IDF** e similaridade de cosseno (Python, Pandas, Scikit-learn)
- 🗄️ [**SQL**](https://github.com/giuliagranado/SQL): estudos práticos de consultas avançadas e modelagem dimensional/relacional

---

<p align="center">✨ Sempre aprendendo, construindo e compartilhando conhecimento! ✨</p>
