
# 🚨 Playbook 01: Resposta a Ransomware

* **Severidade Padrão:** P1 - Crítico
* **Classificação:** TLP:AMBER

## Checklist de Execução

### Fase 1: Detecção e Triagem (0h – 1h)
- [ ] Confirmar autenticidade do alerta (EDR, criação massiva de arquivos ou nota de resgate).
- [ ] Identificar o paciente zero (primeiro host/usuário afetado) e a variante do *ransomware*.
- [ ] Acionar sala de crise em canal fora da rede corporativa comprometida.

### Fase 2: Contenção e Preservação (1h – 4h)
- [ ] **Isolar hosts afetados** via EDR ou desconexão física de rede (**não desligar** os equipamentos para preservar a memória RAM).
- [ ] Desabilitar contas de serviço e usuários suspeitos no Active Directory / IdP.
- [ ] Revogar sessões ativas e chaves de API expostas.
- [ ] Bloquear IPs e domínios de Comando e Controle (C2) no firewall/proxy.
- [ ] Isolar repositórios de backup para impedir que sejam criptografados.
- [ ] Coletar imagem forense (memória/disco) e preservar *logs* antes de qualquer limpeza.

### Fase 3: Erradicação e Recuperação (4h – 48h+)
- [ ] Identificar o vetor de entrada inicial (ex.: falha em VPN, *phishing*, RDP exposto) e aplicar correção.
- [ ] Reconstruir servidores afetados a partir de imagens limpas (*rebuild*).
- [ ] Validar integridade dos backups antes da restauração.
- [ ] Redefinir senhas de todas as contas administrativas (incluindo `krbtgt` duas vezes, se AD comprometido).
- [ ] Restabelecer sistemas seguindo a ordem de criticidade do negócio.

### Fase 4: Obrigações Legais (Brasil - LGPD)
- [ ] Avaliar com o DPO se houve acesso ou exfiltração de dados pessoais.
- [ ] Caso haja risco relevante aos titulares, preparar notificação à **ANPD** em até **3 dias úteis**.
