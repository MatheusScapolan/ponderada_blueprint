# Service Blueprint - Diagrama Mermaid

> **Persona:** Joana - Gerente de Operações SAC / Zamp  
> **Cenário:** Análise de picos anormais de sentimento em período de campanha do Burger King  
> **Módulo 6 - INTELI 2025**

---

## Diagrama completo

```mermaid
flowchart TD

    %% ── EVIDÊNCIAS FÍSICAS / DIGITAIS ──
    EV1["🖥️ EVIDÊNCIA\nTela de login"]
    EV2["🖥️ EVIDÊNCIA\nArquivo CSV\n(campo de upload)"]
    EV3["🖥️ EVIDÊNCIA\nPainel analytics\n(gráficos + alertas)"]
    EV4["🖥️ EVIDÊNCIA\nArquivo exportado\n(CSV / PDF auditável)"]

    %% ── AÇÕES DO CLIENTE (Joana) ──
    AC1["👤 AÇÃO 1\nAcessa a plataforma\n(URL + credenciais)"]
    AC2["👤 AÇÃO 2\nInsere dados\n(upload CSV tickets BK)"]
    AC3["👤 AÇÃO 3\nAnalisa resultados\n(picos, temas, alertas)\nUS01 · US04 · US05"]
    AC4["👤 AÇÃO 4\nSalva resultados\n(exporta relatório)\nUS02"]

    %% Jornada sequencial do cliente
    AC1 --> AC2 --> AC3 --> AC4

    %% Evidências associadas a cada ação
    EV1 -.->|"evidência"| AC1
    EV2 -.->|"evidência"| AC2
    EV3 -.->|"evidência"| AC3
    EV4 -.->|"evidência"| AC4

    %% ── LINHA DE INTERAÇÃO ──
    LI(["━━━━━━━━  LINHA DE INTERAÇÃO  ━━━━━━━━\n(abaixo: o que o sistema faz de forma visível à persona)"])

    AC1 --> LI
    AC2 --> LI
    AC3 --> LI
    AC4 --> LI

    %% ── FRONTSTAGE ──
    FS1["💻 FRONTSTAGE\nExibe tela de login\n⏱ ~1s"]
    FS2["💻 FRONTSTAGE\nBarra de progresso\n(feedback tempo real)"]
    FS3a["💻 FRONTSTAGE\nGráfico de linhas\n(sentimento temporal)\nUS04"]
    FS3b["💻 FRONTSTAGE\nScorecard de urgência\n+ badges de risco\nUS01 · US05"]
    FS4["💻 FRONTSTAGE\nRelatório gerado\n+ botão download\nUS02"]

    LI --> FS1
    LI --> FS2
    LI --> FS3a
    LI --> FS3b
    LI --> FS4

    %% ── LINHA DE VISIBILIDADE ──
    LV(["- - - - - - - -  LINHA DE VISIBILIDADE  - - - - - - - -\n(abaixo: invisível à persona)"])

    FS1 --> LV
    FS2 --> LV
    FS3a --> LV
    FS3b --> LV
    FS4 --> LV

    %% ── BACKSTAGE ──
    BS1["⚙️ BACKSTAGE\nAutenticação JWT/OAuth\n⏱ ~300ms"]
    BS2["⚙️ BACKSTAGE\nParser CSV\n(valida schema + persiste)\n⏱ ~2s / 10k rows"]
    BS3["⚙️ BACKSTAGE\nInferência PLN\n(score + léxico de risco)\n⏱ ≤5s / ticket — US03"]
    BS3b["⚙️ BACKSTAGE — US02\nLog de inferência\n(versão modelo, score,\ntimestamp por ticket)\n⏱ ~50ms adicional"]
    BS4["⚙️ BACKSTAGE\nGeração de arquivo\n(concat. dados + logs\nauditáveis)\n⏱ ~3s"]

    LV --> BS1
    LV --> BS2
    LV --> BS3
    BS3 --> BS3b
    LV --> BS4

    %% ── LINHA DE INTERAÇÃO INTERNA ──
    LII(["· · · · · · · ·  LINHA DE INTERAÇÃO INTERNA  · · · · · · · ·\n(abaixo: sistemas de terceiros)"])

    BS1 --> LII
    BS2 --> LII
    BS3b --> LII
    BS4 --> LII

    %% ── PROCESSOS DE SUPORTE ──
    SP1["🔧 SUPORTE\nIdentity Provider\n(Auth0 / Azure AD\nSSO corporativo)"]
    SP2["🔧 SUPORTE\nAWS S3 + PostgreSQL\n(armazenamento de\nCSVs e resultados)"]
    SP3["🔧 SUPORTE\nGPU workers\n(BERT / DistilBERT\nHuggingFace API)"]
    SP4["🔧 SUPORTE\nReportLab / Pandas\n+ DevOps monitoring\n(Datadog / CloudWatch)"]

    LII --> SP1
    LII --> SP2
    LII --> SP3
    LII --> SP4

    %% ── PONTOS DE FALHA com impacto explícito no Frontstage ──
    PF1["🚨 FALHA 1\nAuth Provider cai\nFrontstage: tela de erro\ncom orientação de suporte"]
    PF2["🚨 FALHA 2\nCSV schema inválido\nFrontstage: mensagem\nde campos ausentes"]
    PF3["🚨 FALHA 3\nGPU timeout > 5s\nFrontstage: spinner\nsubstituído por aviso + fila"]
    PF4["🚨 FALHA 4\nExport service falha\nFrontstage: alerta com\nopção de reexportação"]

    SP1 -->|"falha propaga para"| PF1
    PF1 -->|"impacto visível em"| FS1

    SP2 -->|"falha propaga para"| PF2
    PF2 -->|"impacto visível em"| FS2

    SP3 -->|"falha propaga para"| PF3
    PF3 -->|"impacto visível em"| FS3a

    SP4 -->|"falha propaga para"| PF4
    PF4 -->|"impacto visível em"| FS4

    %% ── ESTILOS ──
    style EV1 fill:#ede9fe,stroke:#7c3aed,color:#3b0764
    style EV2 fill:#ede9fe,stroke:#7c3aed,color:#3b0764
    style EV3 fill:#ede9fe,stroke:#7c3aed,color:#3b0764
    style EV4 fill:#ede9fe,stroke:#7c3aed,color:#3b0764

    style AC1 fill:#d1fae5,stroke:#059669,color:#064e3b
    style AC2 fill:#d1fae5,stroke:#059669,color:#064e3b
    style AC3 fill:#d1fae5,stroke:#059669,color:#064e3b
    style AC4 fill:#d1fae5,stroke:#059669,color:#064e3b

    style LI fill:#e0e7ff,stroke:#4f46e5,color:#1e1b4b

    style FS1 fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style FS2 fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style FS3a fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style FS3b fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style FS4 fill:#dbeafe,stroke:#2563eb,color:#1e3a8a

    style LV fill:#f3f4f6,stroke:#6b7280,color:#111827

    style BS1 fill:#fef3c7,stroke:#d97706,color:#451a03
    style BS2 fill:#fef3c7,stroke:#d97706,color:#451a03
    style BS3 fill:#fef3c7,stroke:#d97706,color:#451a03
    style BS3b fill:#fef9c3,stroke:#ca8a04,color:#451a03
    style BS4 fill:#fef3c7,stroke:#d97706,color:#451a03

    style LII fill:#f9fafb,stroke:#9ca3af,color:#374151

    style SP1 fill:#fee2e2,stroke:#dc2626,color:#450a0a
    style SP2 fill:#fee2e2,stroke:#dc2626,color:#450a0a
    style SP3 fill:#fee2e2,stroke:#dc2626,color:#450a0a
    style SP4 fill:#fee2e2,stroke:#dc2626,color:#450a0a

    style PF1 fill:#fce7f3,stroke:#db2777,color:#500724
    style PF2 fill:#fce7f3,stroke:#db2777,color:#500724
    style PF3 fill:#fce7f3,stroke:#db2777,color:#500724
    style PF4 fill:#fce7f3,stroke:#db2777,color:#500724
```

---

## Legenda das linhas de demarcação

| Linha | Representação | Descrição |
|---|---|---|
| **Linha de Interação** | `━━━` sólida destacada | Separa as ações da persona (Joana) do que o sistema exibe (Frontstage). É onde a experiência do usuário é formada concretamente. |
| **Linha de Visibilidade** | `- - -` tracejada | Tudo abaixo é invisível à persona. Separa o Frontstage do Backstage. |
| **Linha de Interação Interna** | `· · ·` pontilhada | Separa os processos internos (Backstage) dos sistemas de terceiros (Processos de Suporte). |

---

## Rastreabilidade das User Stories no Blueprint

| US | Descrição | Ação do cliente | Frontstage | Backstage |
|---|---|---|---|---|
| **US01** | Ordenação da fila por urgência | Ação 3 — analisa resultados | FS3b (scorecard de urgência) | BS3 (inferência ordena por score) |
| **US02** | Consistência e reprodutibilidade da classificação | Ação 4 — salva resultados | FS4 (log auditável exportado) | BS3b (log com versão, score e timestamp por ticket) |
| **US03** | Classificação automática em até 5 segundos | Implícita na Ação 3 | FS3a/b (exibição em tempo hábil) | BS3 (critério de latência ≤5s monitorado por log) |
| **US04** | Visualização de tópicos por tema e período | Ação 3 — analisa resultados | FS3a (gráfico de linhas temporal + barras por tema) | BS3 (agrupamento semântico por tema) |
| **US05** | Destaque visual de tickets com risco jurídico | Ação 3 — analisa resultados | FS3b (badge de risco jurídico/sanitário) | BS3 (léxico de termos críticos — PROCON, vigilância sanitária) |

---

## Pontos de falha e impacto no Frontstage

| Ponto de falha | Causa no Suporte | Efeito no Backstage | Impacto visível no Frontstage | Solução recomendada |
|---|---|---|---|---|
| Auth Provider cai | SP1 indisponível | BS1 não completa autenticação | FS1 exibe tela de erro sem resposta | Mensagem orientativa com link de suporte |
| CSV com schema inválido | SP2 / parser rejeita arquivo | BS2 retorna erro de validação | FS2 exibe mensagem com campos ausentes identificados | Validação de schema no frontend antes do upload |
| GPU timeout maior que 5s | SP3 sobrecarregado | BS3 estoura limite de latência | FS3a substitui spinner por aviso de timeout com opção de fila | Circuit breaker com fallback de reprocessamento parcial |
| Export service com erro | SP4 falha | BS4 não gera o arquivo | FS4 exibe alerta com opção de reexportação | Dados persistidos no DB garantem reprocessamento sem perda |
