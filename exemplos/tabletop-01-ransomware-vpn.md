# 🧪 Estudo de Caso (Tabletop): Exploração de VPN e Tentativa de Ransomware

> **Objetivo:** Demonstrar a aplicação prática do manual diante de uma vulnerabilidade crítica explorada antes da aplicação do *patch*.

## 1. Cenário Simulado
* **Data:** Segunda-feira, 14/09/2026, às 07:45.
* **Contexto:** Na sexta-feira anterior, foi divulgada uma vulnerabilidade crítica (CVSS 9.8, incluída no catálogo CISA KEV) no appliance de VPN da empresa. A correção estava agendada para terça-feira.
* **Evento Inicial:** O SIEM dispara um alerta de alta severidade indicando execução de *PowerShell* ofuscado e tentativa de desativação do agente EDR em dois servidores de arquivos internos, originados a partir de uma conta de suporte técnico conectada via VPN durante a madrugada.

---

## 2. Cronograma de Execução da Resposta

### ⏱️ Hora 0 – 1: Detecção e Classificação
* **Ação (SOC):** Confirma que o tráfego malicioso veio de um IP externo autenticado na VPN com a conta `suporte.legado` (que não possuía MFA ativo).
* **Decisão (CISO):** Classifica o incidente como **P1 - Crítico** (risco iminente de *ransomware* e acesso a servidores de arquivos corporativos) sob sigilo **TLP:RED**.
* **Comunicação:** Abertura da sala de crise via canal alternativo seguro.

### ⏱️ Hora 1 – 4: Contenção e Preservação
* **Contenção de Identidade:** Conta `suporte.legado` desativada no Active Directory; todas as sessões ativas na VPN encerradas.
* **Contenção de Rede:** Os dois servidores de arquivos afetados são isolados via console do EDR (mantidos ligados para coleta de memória). O appliance de VPN tem o acesso externo temporariamente bloqueado no firewall de borda até a aplicação do *patch* emergencial.
* **Proteção de Backup:** Equipe de Infraestrutura desconecta logicamente o repositório de backups imutáveis da rede principal.
* **Forense:** Captura de *dump* de memória RAM e cópia dos *logs* de autenticação da VPN e do Windows Event Log antes de qualquer limpeza.

### ⏱️ Hora 4 – 24: Erradicação e Recuperação
* **Análise Forense:** A investigação revela que o invasor explorou a falha da VPN, obteve acesso com a conta sem MFA e tentou rodar um script de criptografia, mas foi bloqueado pela proteção contra adulteração (*tamper protection*) do EDR. Nenhum arquivo foi criptografado, mas houve leitura de uma pasta do RH.
* **Erradicação:** Aplicação do *patch* crítico na VPN, ativação de MFA obrigatório para 100% das contas e reinstalação limpa dos dois servidores afetados.

### ⏱️ Hora 24 – 72: Avaliação Legal (LGPD)
* **Análise do DPO:** Como a pasta acessada continha dados cadastrais e bancários de 450 colaboradores, configura-se risco relevante aos titulares.
* **Ação Regulatória:** O Jurídico/DPO prepara a comunicação oficial à **ANPD** e o aviso individual aos colaboradores dentro do prazo legal de **3 dias úteis**.

---

## 3. Lições Aprendidas e Melhorias Geradas
1. **Revisão de SLA:** Vulnerabilidades críticas em ativos de borda (VPN/Firewall) presentes no catálogo KEV passam a ter SLA máximo de **24 horas** (mesmo em fins de semana).
2. **Hardening de Identidade:** Auditoria imediata para eliminar contas de serviço com permissão de login interativo e exigir MFA em todas as conexões remotas.
