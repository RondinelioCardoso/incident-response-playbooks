# 📢 Modelo de Comunicação de Incidente (LGPD / ANPD)

> **Base Legal:** Art. 48 da LGPD e Resolução CD/ANPD nº 15/2024.  
> **Prazo:** Até **3 dias úteis** a partir da ciência de que o incidente afetou dados pessoais (6 dias úteis para agentes de pequeno porte).

---

## Parte A: Formulário de Notificação à ANPD (Resumo Executivo)

* **Tipo de Comunicação:** [ ] Preliminar  |  [X] Completa
* **Controlador:** [Nome da Organização / CNPJ]
* **Encarregado (DPO):** [Nome Completo, E-mail e Telefone]
* **Data e Hora da Detecção:** DD/MM/AAAA às HH:MM
* **Data e Hora da Ciência (impacto em dados pessoais):** DD/MM/AAAA às HH:MM

### 1. Descrição do Incidente
* **Natureza:** [Ex.: Acesso não autorizado via exploração de vulnerabilidade em VPN, sem criptografia de arquivos.]
* **Sistemas Afetados:** [Ex.: Servidor de arquivos interno do departamento de RH.]

### 2. Dados Pessoais e Titulares Afetados
* **Quantidade estimada de titulares:** [Ex.: 450 colaboradores ativos.]
* **Categorias de dados envolvidos:** [Ex.: Nome completo, CPF, endereço residencial e dados bancários para folha de pagamento.]
* **Dados sensíveis ou grupos vulneráveis?** [ ] Sim  |  [X] Não

### 3. Medidas Técnicas e de Segurança Adotadas
* **Antes do incidente:** Monitoramento via SIEM/EDR, segmentação de rede e backups imutáveis.
* **Após o incidente:** Bloqueio imediato da VPN, aplicação do *patch* de emergência, revogação de credenciais, ativação obrigatória de MFA e reconstrução dos servidores afetados.

---

## Parte B: Modelo de Comunicado aos Titulares Afetados

**Assunto:** Aviso importante sobre segurança da informação e proteção de seus dados pessoais

Olá, **[Nome do Titular]**,

A **[Nome da Empresa]** preza pela transparência e pela segurança das suas informações. Escrevemos para informar que, no dia **[DD/MM/AAAA]**, identificamos um incidente de segurança que resultou no acesso não autorizado a um de nossos servidores internos.

**Quais dados foram envolvidos?**  
Nossa investigação técnica apontou que houve acesso aos seguintes dados cadastrais: **[listar dados, ex.: nome completo, CPF e dados bancários]**. Ressaltamos que senhas de acesso a sistemas externos e dados de cartão de crédito **não** foram afetados.

**O que já fizemos para conter o problema?**  
Assim que a atividade foi detectada, nossa equipe de segurança isolou os servidores afetados, bloqueou o acesso indevido, aplicou as correções necessárias e reforçou os controles de autenticação. Também já comunicamos formalmente a Autoridade Nacional de Proteção de Dados (ANPD).

**Como você pode se proteger?**  
Embora não haja indícios de uso indevido das informações até o momento, recomendamos que você:
* Desconfie de contatos, e-mails ou mensagens solicitando confirmação de dados ou pagamentos em nome da empresa;
* Ative a autenticação em dois fatores (MFA) em suas contas pessoais e bancárias;
* Acompanhe suas movimentações financeiras regularmente.

**Canal de Atendimento**  
Caso tenha qualquer dúvida ou precise de suporte adicional, entre em contato diretamente com nosso Encarregado pelo Tratamento de Dados Pessoais (DPO) pelo e-mail **[dpo@empresa.com.br]** ou pelo telefone **[0800-000-0000]**.

Atenciosamente,  
**Equipe de Segurança da Informação e Privacidade — [Nome da Empresa]**
