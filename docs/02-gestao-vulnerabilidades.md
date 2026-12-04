# 🔍 Fluxo de Triagem e Correção de Vulnerabilidades

A priorização não depende apenas da nota **CVSS**, mas do risco real ao ambiente:

1. **Exploração Ativa:** A falha consta no catálogo **CISA KEV**?
2. **Probabilidade:** Qual a pontuação **EPSS** (*Exploit Prediction Scoring System*)?
3. **Exposição:** O ativo está acessível diretamente pela internet ou contém dados pessoais?

## SLAs de Remediação

| Prioridade | Condição | Prazo Máximo para Correção | Medida Paliativa (Workaround) |
| :--- | :--- | :---: | :--- |
| **Emergencial** | Crítica/Alta + Exposta à internet + Exploração ativa (KEV) | **48 horas** | Bloqueio no WAF ou isolamento de rede imediato |
| **Alta** | CVSS ≥ 7.0 em servidor de produção | **7 dias** | Segmentação de acesso via VPN/Firewall |
| **Média** | CVSS 4.0 a 6.9 em ambiente interno | **30 dias** | Monitoramento reforçado no SIEM |
| **Baixa** | CVSS < 4.0 sem histórico de exploração | **90 dias** | Janela regular de manutenção |
