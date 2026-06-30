## 📋 Catálogo de Agentes

### 1. Agente Coletor (The Scraper/Ingestion Agent)
* **Responsabilidade:** Monitorar continuamente sites de estatísticas (Flashscore, Sofascore) e APIs de casas de apostas (Bet365, Pinnacle, Betfair).
* **Tecnologias-Chave:** `Python`, `Playwright`, `Asyncio`, `BeautifulSoup`.
* **Gatilho de Ação:** Execução agendada (cron) a cada 30 segundos para Live Matches e a cada 6 horas para Pre-Match.
* **Outputs:** JSON estruturado enviado para a fila de processamento raw.

### 2. Agente Processador e Engenheiro de Features (The Data Engineer Agent)
* **Responsabilidade:** Consumir dados brutos, normalizar nomes de times/atletas, calcular métricas históricas (médias de gols, posse de bola, xG - Expected Goals) e converter Odds em Probabilidades Implícitas.
* **Tecnologias-Chave:** `Pandas`, `NumPy`, `Scikit-learn`.
* **Métricas Calculadas de Forma Autônoma:**
    * Forma recente dos times (últimos 5 jogos).
    * Média de gols marcados/sofridos dentro e fora de casa.
    * Cálculo do *Over/Under* histórico e *Both Teams to Score (BTTS)*.

### 3. Agente Precificador (The Pricing Engine Agent)
* **Responsabilidade:** Executar os modelos preditivos de Machine Learning para calcular a **Odd Justa (Fair Odd)** de um evento antes da abertura do mercado ou em tempo real.
* **Tecnologias-Chave:** `XGBoost`, `LightGBM`, `Poisson Distribution Models`.
* **Lógica Interna:** Utiliza regressão e classificação probabilística cruzando dados históricos e variáveis de contexto (desfalques, clima, peso do jogo).

### 4. Agente Analista de Valor (The Value Betting Agent)
* **Responsabilidade:** Comparar em tempo real a *Fair Odd* gerada pelo **Agente Precificador** com as odds reais oferecidas pelo mercado (coletadas pelo **Agente Coletor**).
* **Objetivo:** Encontrar **Valor Esperado Positivo (+EV)**.
* **Fórmula Base de Decisão:**
    $$\\text{Expected Value (EV)} = (\\text{Probabilidade Calculada} \\times \\text{Odd do Mercado}) - 1$$
* **Ação:** Se $EV > 0.05$ (5% de margem de valor), dispara uma ordem ou alerta de aposta.

### 5. Agente Monitor de Risco e Anomalias (The Risk & Audit Agent)
* **Responsabilidade:** Monitorar flutuações bruscas de mercado (*Dropping Odds*), volumes anormais de apostas captados por exchanges e inconsistências nos modelos internos.
* **Tecnologias-Chave:** `Isolation Forest` (Scikit-learn) para detecção de anomalias.
* **Ação:** Bloqueia operações automatizadas se detectar movimentações suspeitas que fujam do padrão estatístico do mercado.

---

## 🛠️ Protocolo de Comunicação e Orquestração

* **Orquestração:** Os agentes podem ser coordenados usando frameworks como `CrewAI` ou `LangGraph` para tomada de decisões complexas que envolvam interpretação de notícias (usando LLMs).
* **Memória Compartilhada:** Redis (para cache de odds de curto prazo) e PostgreSQL/TimescaleDB (para o histórico de preços e features).


