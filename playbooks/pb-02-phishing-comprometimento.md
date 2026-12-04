# 🎣 Playbook 02: Phishing e Comprometimento de Conta (BEC / Identity)

* **Severidade Padrão:** P2 - Alto (sobe para **P1 - Crítico** se envolver conta privilegiada ou desvio financeiro)
* **Classificação:** TLP:AMBER

## Gatilhos de Ativação
* Denúncia de e-mail suspeito pelo usuário com confirmação de clique ou inserção de credenciais.
* Alerta de *Impossible Travel* (login simultâneo em locais geograficamente distantes).
* Criação de regras suspeitas de encaminhamento automático na caixa de entrada.
* Registro de novo dispositivo MFA não reconhecido pelo usuário.

---

## Checklist de Execução

### Fase 1: Triagem e Escopo (0h – 30m)
- [ ] Coletar o arquivo original do e-mail (`.eml` ou `.msg`) com cabeçalhos completos.
- [ ] Extrair indicadores de compromisso (IoCs): remetente, IP de origem, URLs maliciosas e *hashes* de anexos.
- [ ] Pesquisar nos *logs* do servidor de e-mail quantos outros usuários receberam, abriram ou clicaram na mensagem.
- [ ] Verificar nos *logs* de identidade (Entra ID / Okta / Google Workspace) se houve autenticação bem-sucedida após o horário do clique.

### Fase 2: Contenção Imediata (30m – 2h)
- [ ] **Revogar todas as sessões ativas** e *tokens* OAuth da(s) conta(s) comprometida(s).
- [ ] Redefinir a senha do usuário (via canal seguro fora do e-mail afetado) e redefinir/revalidar o MFA.
- [ ] Remover o e-mail malicioso de todas as caixas de entrada da organização (*purge*).
- [ ] Bloquear domínio remetente, IPs e URLs no *Secure Email Gateway*, proxy e firewall.
- [ ] Caso haja indícios de fraude financeira (BEC), acionar imediatamente o departamento financeiro para reter transferências.

### Fase 3: Erradicação e Investigação (2h – 8h)
- [ ] Auditar regras de caixa de entrada (ex.: exclusão automática ou encaminhamento externo) e removê-las.
- [ ] Revisar aplicativos integrados com permissões delegadas na conta do usuário.
- [ ] Analisar *logs* de acesso a arquivos (SharePoint, OneDrive, Google Drive) para verificar se houve exfiltração de documentos.
- [ ] Executar varredura completa no dispositivo do usuário caso algum anexo tenha sido baixado/executado.

### Fase 4: Recuperação e Pós-Incidente (8h – 24h)
- [ ] Liberar o acesso normal da conta após validação de limpeza.
- [ ] Notificar o DPO caso arquivos contendo dados pessoais tenham sido acessados.
- [ ] Agendar treinamento de reciclagem e conscientização direcionado ao usuário afetado.
