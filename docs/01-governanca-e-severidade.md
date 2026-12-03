# ⚖️ Governança, Papéis e Classificação de Severidade

## 1. Matriz RACI (Resposta a Incidentes)

* **R** = Responsável pela execução | **A** = Aprovador (Dono da decisão) | **C** = Consultado | **I** = Informado

| Atividade | Analista SOC / CSIRT | Líder de Segurança (CISO) | Infraestrutura / TI | Jurídico / DPO | Diretoria |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Triagem e análise técnica inicial | **R** | **A** | C | I | - |
| Isolamento de sistemas críticos | **R** | **A** | C | I | I |
| Avaliação de impacto em dados (LGPD) | C | C | I | **R / A** | I |
| Notificação à ANPD / Titulares | I | C | - | **R** | **A** |
| Comunicação externa / Imprensa | - | C | - | C | **R / A** |

## 2. Classificação de Severidade e SLAs

| Nível | Critério de Impacto | Tempo de Resposta (SLA) | Frequência de Atualização |
| :--- | :--- | :---: | :---: |
| **P1 - Crítico** | Paralisação de serviços essenciais, *ransomware* ativo ou vazamento confirmado de dados sensíveis. | **15 min** | A cada 1 hora |
| **P2 - Alto** | Comprometimento de conta privilegiada ou exploração ativa de vulnerabilidade em ativo exposto. | **1 hora** | A cada 4 horas |
| **P3 - Médio** | *Malware* isolado em estação de trabalho sem movimentação lateral detectada. | **4 horas** | Diária |
| **P4 - Baixo** | Tentativas bloqueadas de *phishing* ou varreduras de porta sem sucesso. | **24 horas** | Semanal |

## 3. Protocolo de Compartilhamento (TLP 2.0)

* **TLP:RED** — Uso exclusivo dos participantes da sala de crise. Proibido encaminhar.
* **TLP:AMBER** — Compartilhamento restrito à equipe interna e fornecedores sob NDA.
* **TLP:CLEAR** — Informação pública (ex.: comunicados oficiais após contenção).
