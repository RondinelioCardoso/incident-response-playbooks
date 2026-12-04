# 🛡️ Manual de Resposta a Incidentes e Gestão de Vulnerabilidades

Repositório contendo políticas, matrizes de decisão, *playbooks* operacionais e modelos regulatórios baseados nos frameworks **NIST SP 800-61**, **ISO/IEC 27035** e nas diretrizes brasileiras (**CERT.br** e **ANPD**).

> **Nota:** Projeto de estudo e portfólio que simula o ambiente operacional de resposta a incidentes e governança de uma empresa de tecnologia de médio porte.

## 📂 Estrutura do Repositório

### 📘 Governança e Processos (`/docs`)
* **[01 - Governança e Severidade](docs/01-governanca-e-severidade.md):** Matriz RACI, níveis de criticidade (P1–P4), SLAs de resposta e protocolo TLP 2.0.
* **[02 - Gestão de Vulnerabilidades](docs/02-gestao-vulnerabilidades.md):** Fluxo de triagem (CVSS + EPSS + CISA KEV) e prazos de remediação.

### 🚨 Playbooks Operacionais (`/playbooks`)
* **[PB-01 - Ransomware](playbooks/pb-01-ransomware.md):** Checklist de detecção, isolamento, preservação forense e recuperação.
* **[PB-02 - Phishing e Comprometimento de Conta](playbooks/pb-02-phishing-comprometimento.md):** Contenção de identidade, revogação de sessões e investigação de BEC.

### 📋 Templates e Conformidade (`/templates`)
* **[Relatório Pós-Incidente](templates/relatorio-pos-incidente.md):** Modelo de linha do tempo, análise de causa raiz (RCA) e lições aprendidas.
* **[Comunicado ANPD e Titulares (LGPD)](templates/comunicado-anpd-e-titulares.md):** Formulário de notificação regulatória e aviso aos titulares (Resolução CD/ANPD nº 15/2024).

### 🧪 Simulações Práticas (`/exemplos`)
* **[Tabletop 01 - Exploração de VPN e Ransomware](exemplos/tabletop-01-ransomware-vpn.md):** Estudo de caso cronológico aplicando os playbooks e prazos da LGPD.

## 🔄 Ciclo de Vida Adotado

```mermaid
graph LR
    A[1. Preparação] --> B[2. Detecção e Análise]
    B --> C[3. Contenção, Erradicação e Recuperação]
    C --> D[4. Atividade Pós-Incidente]
    D -.-> A
```
