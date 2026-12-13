# Modelagem de ameaças — StudyHub

> Cenário fictício. Este modelo se baseia somente em `lab/system-description.md` e na confirmação, nesta conversa, do desenho do fluxo. Não foram usados dados reais nem feitas verificações no sistema em execução. O modelo não é pentest, auditoria de conformidade ou garantia de segurança.

## Escopo e objetivo

Modelar o MVP do StudyHub antes do lançamento, priorizando ativos, ameaças STRIDE e decisões de mitigação. O resultado deve apoiar o backlog e uma decisão de prontidão para lançamento. O escopo cobre navegador, Nginx, API Node.js/Express, PostgreSQL, Redis, object storage, painel administrativo, autenticação, upload/download, integrações de e-mail, Google OAuth e gateway de pagamento, operação da VM, logs e backups.

Inclui também a feature planejada de compartilhamento por link, mas como risco futuro: ela não deve ser habilitada antes de decisões de produto e controles específicos. Fora do escopo: revisão de código, teste ativo, pentest, validação jurídica da LGPD, avaliação dos provedores externos e análise detalhada do ambiente de nuvem.

## Premissas e limites

### Relatado, verificado, hipótese, não informado e desconhecido

| Nível | Informação usada neste modelo |
|---|---|
| Verificado no artefato | O arquivo `lab/system-description.md` descreve os atores, funcionalidades, arquitetura, dados e decisões em aberto apresentados abaixo. Isso verifica o conteúdo do cenário, não a configuração ou o comportamento de um sistema real. |
| Relatado no cenário | Bucket com leitura pública; JWT válido por sete dias salvo em `localStorage`; API confia no papel do JWT; ausência de MFA; sessões sem revogação antecipada; SSH com chave compartilhada; `.env` na VM; deploy manual; backup diário no mesmo provedor e sem teste de restauração. Tratar como estado descrito, não como evidência de produção. |
| Hipótese | A aplicação será acessível pela internet no lançamento, pois é uma plataforma web para visitantes e alunos e usa HTTPS. Se houver restrição de rede, a probabilidade de algumas ameaças externas diminui, mas não elimina riscos de contas comprometidas, abuso interno ou exposição do bucket. |
| Hipótese | A API conversa com o gateway, Google OAuth, e-mail, PostgreSQL, Redis e object storage conforme o desenho informado. Detalhes de callbacks, webhooks, credenciais e permissões não foram fornecidos. |
| Não informado | Regras de autorização por recurso; proteção contra XSS/CSRF; configuração e rotação da chave JWT; MFA planejado; limites efetivos de requisição; assinatura e idempotência de webhooks; configuração de OAuth; retenção e conteúdo dos logs; criptografia e isolamento dos backups; RPO/RTO; segregação de ambientes e permissões da nuvem. |
| Desconhecido | Volume de acessos no lançamento e se/como os PDFs serão moderados ou verificados. O próprio cenário registra essas decisões como abertas. |
| Desconhecido | Aplicabilidade e obrigações específicas da LGPD. O modelo não conclui conformidade; a equipe deve confirmar isso com orientação apropriada. |
| Divergência a resolver | O cenário menciona lançamento em dois meses no contexto e em duas semanas na seção de operação. Produto deve confirmar a data e ajustar responsáveis e prazos antes de assumir qualquer cronograma. |

Os riscos abaixo são cenários plausíveis, não afirmações de que uma vulnerabilidade foi explorada. Onde a falha depende de configuração não descrita, isso está indicado como condição a validar.

## Visão do sistema

### Atores

| Ator | Acesso/ação descritos | Observação de segurança |
|---|---|---|
| Visitante | Ver página inicial, criar conta e entrar | Externo, sem conta autenticada. |
| Aluno | Criar trilhas, enviar materiais, comentar e assinar o premium | Conteúdo e progresso podem ser privados; regras por recurso precisam ser confirmadas. |
| Instrutor | Publicar conteúdo oficial e moderar comentários de suas trilhas | A promoção é manual por administrador; fluxo formal de aprovação não existe. |
| Administrador | Gerenciar usuários, conteúdo, assinaturas e denúncias | Privilégio amplo; sem MFA segundo o cenário. |
| Suporte | Consultar dados de conta para chamados | Escopo de consulta não está definido; não deveria alterar conteúdo. |
| Provedor de e-mail | Enviar confirmação e recuperação de senha | Terceiro que recebe dados necessários ao envio; detalhes de integração não informados. |
| Google | Autenticar login social | Regras de associação de conta e validação do fluxo precisam ser confirmadas. |
| Gateway de pagamento | Processar assinatura e cobranças recorrentes | A plataforma guarda identificador do cliente, plano, status e histórico; não armazena número do cartão. |
| Atacante externo | Ator de ameaça, não usuário legítimo | Pode tentar abusar de interfaces públicas, credenciais roubadas ou conteúdo exposto. Não é um componente do sistema. |

### Ativos e dados

Prioridade: Alta = proteger antes do lançamento; Média = controles e decisões no ciclo de lançamento; Planejada = controlar antes de habilitar a feature.

| ID | Ativo | Objetivos de segurança (CIA) | Prioridade e motivo |
|---|---|---|---|
| A-01 | Contas, e-mails, hashes de senha, sessões/JWT e recuperação de senha | C: impedir tomada/exposição; I: preservar identidade e papel; A: permitir acesso legítimo | Alta — controla o acesso a todos os demais ativos. |
| A-02 | Papéis, permissões e isolamento entre aluno, instrutor, suporte e admin | I: impedir mudanças indevidas; C: restringir dados por função/recurso; A: manter gestão confiável | Alta — erro aqui pode ampliar acesso a todo o sistema. |
| A-03 | Trilhas, comentários, denúncias, PDFs e eventuais dados pessoais de terceiros nesses arquivos | C: restringir conteúdo privado; I: evitar alteração/substituição; A: preservar conteúdo | Alta — PDFs podem conter dados de terceiros e o bucket é descrito como público. |
| A-04 | Progresso e anotações privadas | C: impedir leitura por outros usuários; I: preservar registros; A: manter disponibilidade | Alta — dados pessoais e privados dos alunos. |
| A-05 | Assinaturas, status de cobrança e identificadores do gateway | I: evitar ativação/cancelamento indevido; C: limitar exposição; A: manter estado financeiro correto | Alta — afeta cobrança, acesso premium e confiança. O número do cartão não é armazenado segundo o cenário. |
| A-06 | Ações administrativas e de suporte | I: preservar decisões; R: permitir atribuição e auditoria; C: restringir consultas | Alta — ações privilegiadas podem afetar vários usuários. |
| A-07 | VM, chaves SSH, `.env`, credenciais de serviços e segredos de assinatura | C: impedir roubo; I: evitar alteração do ambiente; A: manter controle operacional | Alta — acesso ao host pode expor dados e integrações. |
| A-08 | PostgreSQL, Redis e backups | C: limitar acesso; I: manter consistência; A: recuperar o serviço e os dados | Alta — banco e cache concentram estado; restauração não foi testada. |
| A-09 | Logs, métricas e registros de acesso/erro | C: evitar dados sensíveis; I: preservar integridade; R: investigar incidentes | Média/Alta — conteúdo, acesso e retenção não estão especificados. |
| A-10 | Disponibilidade da aplicação e do fluxo de login/upload | A: atender usuários; I: evitar estado inconsistente durante falhas | Alta — aplicação, PostgreSQL e Redis estão concentrados em uma VM. |
| A-11 | Futuro link público de compartilhamento | C: limitar ao conteúdo intencional; I: manter escopo e revogação; A: servir o conteúdo | Planejada — acesso sem conta é intenção, mas validade, escopo e revogação ainda não foram decididos. |

### Fluxo de dados (Mermaid)

```mermaid
flowchart LR
  subgraph EXT[Entidades externas]
    U[Visitante / aluno / instrutor / admin / suporte]
    G[Google OAuth]
    E[Provedor de e-mail]
    P[Gateway de pagamento]
    O[Object storage]
    L[Serviço de logs do provedor de nuvem]
  end

  subgraph APP[Ambiente StudyHub — VM na nuvem]
    N[Nginx]
    API[API Node.js / Express]
    DB[(PostgreSQL)]
    R[(Redis — sessão e rate limit)]
  end

  U -->|HTTPS: SPA, login, conteúdo e chamadas REST| N
  N -->|Requisições /api| API
  API <-->|Dados de conta, conteúdo, progresso e cobrança| DB
  API <-->|Sessão e estado de rate limit| R
  API -->|Upload e gravação de PDF| O
  U -->|Download pela URL do bucket| O
  API <-->|Autenticação social — fluxo/callback a confirmar| G
  API -->|Confirmação e recuperação de conta| E
  API <-->|Operações de assinatura — webhook a confirmar| P
  API -->|Logs de operação — fontes/campos a confirmar| L

  classDef boundary fill:#fff,stroke:#555,stroke-dasharray:5 5;
  class EXT,APP boundary;
```

O diagrama representa o desenho aprovado e informado no cenário; não especifica detalhes não fornecidos, como o caminho de callback do OAuth, o sentido e a autenticação do webhook do gateway, o método de emissão da URL do bucket ou os fluxos do plano de controle da nuvem.

### Fronteiras de confiança

| ID | Fronteira | Por que importa |
|---|---|---|
| F-01 | Internet/navegador ↔ Nginx | Entrada pública HTTPS; conteúdo e requisições do navegador não são confiáveis. |
| F-02 | Nginx ↔ API | Proxy e aplicação têm responsabilidades distintas; cabeçalhos e roteamento devem ser validados. |
| F-03 | API ↔ PostgreSQL/Redis | Dados e sessão dependem de credenciais e permissões da aplicação; acesso local à VM não elimina risco de comprometimento do host. |
| F-04 | API/navegador ↔ object storage | O bucket tem leitura pública descrita; a URL direta pode contornar controles da API. |
| F-05 | StudyHub ↔ Google, e-mail e gateway | Integrações externas; identidade, callbacks, eventos e segredos exigem validação específica. |
| F-06 | Aluno ↔ instrutor ↔ suporte ↔ administrador | Papéis e dados têm privilégios distintos; os controles precisam existir no servidor e por recurso. |
| F-07 | Pessoas desenvolvedoras ↔ SSH/VM/segredos | Chave compartilhada e arquivo `.env` criam uma fronteira operacional de alto impacto. |
| F-08 | VM ↔ serviço de logs e backups do provedor | Permissões, retenção, isolamento e restauração são dependências externas ainda não detalhadas. |

Versão textual: usuário acessa o Nginx por HTTPS; Nginx encaminha chamadas à API. A API usa PostgreSQL e Redis, grava PDFs no object storage e integra-se com Google, e-mail e gateway. O navegador baixa PDFs diretamente do bucket conforme descrito. Proxy e API enviam logs ao serviço do provedor. A API, o banco e Redis estão na mesma VM; o bucket e os serviços externos ficam fora dela.

## Ameaças (STRIDE)

Notas de 1 a 5. A matriz usada é: impacto alto (4–5) + probabilidade baixa (1–2) = Alto; impacto alto + probabilidade média (3) = Alto; impacto alto + probabilidade alta (4–5) = Crítico; impacto médio (3) + probabilidade baixa/média = Médio e + alta = Alto; impacto baixo (1–2) = Baixo para probabilidade baixa/média e Médio para alta.

| ID | Elemento | Ativo/ator | STRIDE | Cenário | Impacto | Probabilidade | Risco | Mitigação |
|---|---|---|---|---|---:|---:|---|---|
| TM-01 | Navegador, JWT e API | A-01; aluno/instrutor; atacante externo | Spoofing | Token de longa duração roubado do navegador ou credencial comprometida permite assumir uma conta. O cenário informa `localStorage`, validade de sete dias, ausência de MFA e impossibilidade de revogação antecipada; XSS ou roubo de credencial não foi confirmado. | 5 | 3 | Alto | C-01, C-02, C-09, C-16 |
| TM-02 | Rotas administrativas e validação do JWT | A-02, A-06, A-07; admin; atacante com conta ou credencial comprometida | Elevation of privilege | Comprometimento de uma conta administrativa, atribuição indevida de papel ou falha na verificação do papel no servidor permite ações de alto privilégio. A API confiar no papel do JWT é relatado; possibilidade de forjar token sem a chave não é presumida. | 5 | 3 | Alto | C-01, C-02, C-03, C-10, C-16 |
| TM-03 | Endpoints REST de conteúdo e progresso | A-03, A-04; aluno/instrutor; atacante autenticado | Information disclosure / Elevation of privilege | Usuário altera um identificador ou chama endpoint de outro papel e acessa/edita trilha, comentário, denúncia, progresso ou anotação de outra pessoa se a autorização por recurso não for aplicada no servidor. Essa regra não foi informada. | 5 | 3 | Alto | C-04, C-10, C-16 |
| TM-04 | Object storage e URLs de PDF | A-03; alunos e terceiros; qualquer pessoa com acesso à URL | Information disclosure | A leitura pública do bucket permite que conteúdo destinado a um público limitado, inclusive PDF com dados pessoais de terceiros, seja acessado ou redistribuído fora da plataforma. A leitura pública é descrita explicitamente no cenário. | 4 | 5 | Crítico | C-05, C-15, C-16 |
| TM-05 | Endpoint de upload e entrega de PDF | A-03, A-10; aluno; outros usuários | Tampering / Denial of service / Information disclosure | Arquivo inadequado ou conteúdo ativo pode ser publicado/servido sem validação suficiente; uploads repetidos também podem consumir recursos. O cenário informa validação de extensão e tamanho, mas não confirma inspeção de conteúdo, quarentena ou política de entrega segura. | 4 | 3 | Alto | C-06, C-09, C-15, C-16 |
| TM-06 | Integração com gateway | A-05; StudyHub; gateway/atacante | Tampering / Spoofing / Elevation of privilege | Evento de cobrança falsificado, repetido ou processado fora de ordem altera o status premium ou o histórico se assinatura, idempotência e reconciliação não forem aplicadas. Esses controles não foram informados; não se afirma que o gateway aceite eventos sem validação. | 4 | 3 | Alto | C-07, C-15, C-16 |
| TM-07 | Login e associação com Google | A-01, A-02; aluno; atacante | Spoofing / Elevation of privilege | Associação de conta por e-mail, se não validar emissor e e-mail verificado e não proteger o fluxo OAuth, pode vincular uma identidade à conta errada. O cenário informa associação por e-mail, mas não os controles do protocolo. | 4 | 2 | Alto | C-08, C-16 |
| TM-08 | Recuperação de senha e sessões | A-01; aluno; atacante com acesso ao e-mail/link | Spoofing | Link de recuperação pode ser usado indevidamente se vazar ou se o fluxo não controlar enumeração, uso, consumo e invalidação de sessões. O cenário relata token de uso único válido por uma hora, o que reduz parte do risco, mas não foi verificado. | 4 | 2 | Alto | C-01, C-02, C-09, C-16 |
| TM-09 | Nginx, API, Redis e VM única | A-10; todos os usuários; atacante externo | Denial of service | Requisições repetidas ou uploads de até 50 MB podem saturar API, disco, rede ou VM e indisponibilizar serviços compartilhados. Há Redis associado a rate limit, mas limites e cobertura não foram confirmados; não há WAF/CDN dedicada e a arquitetura é de VM única. | 4 | 3 | Alto | C-09, C-15, C-16 |
| TM-10 | Ferramentas de suporte/admin | A-02, A-03, A-04, A-06; suporte/admin; usuário interno ou conta comprometida | Information disclosure / Elevation of privilege | O suporte pode consultar dados de conta, mas o escopo mínimo por chamado não está definido. Uma conta de suporte excessivamente ampla ou comprometida pode expor dados de vários usuários. | 4 | 3 | Alto | C-03, C-10, C-16 |
| TM-11 | Ações administrativas e logs | A-06, A-09; administrador; ator interno | Repudiation | Ação administrativa sobre usuário, conteúdo, denúncia ou assinatura pode ser negada ou investigada com dificuldade se não houver trilha de auditoria atribuível e protegida. O cenário menciona logs de acesso/erro, não confirma auditoria de ações administrativas. | 3 | 3 | Médio | C-10, C-15 |
| TM-12 | SSH, VM, `.env` e deploy | A-07, A-08; equipe; atacante que comprometa uma chave/estação | Spoofing / Tampering / Information disclosure / Elevation of privilege | Chave SSH compartilhada, segredos armazenados na VM e deploy manual podem permitir acesso sem atribuição individual, roubo de credenciais ou alteração do ambiente caso uma chave/estação seja comprometida. | 5 | 3 | Alto | C-11, C-15, C-16 |
| TM-13 | Backups e recuperação | A-08, A-10; equipe/provedor; atacante ou falha operacional | Denial of service / Tampering | Falha, exclusão maliciosa ou incidente no ambiente pode deixar o time sem recuperação confiável: backups estão no mesmo provedor e restauração nunca foi testada. Isolamento, imutabilidade e RPO/RTO são desconhecidos. | 5 | 3 | Alto | C-12, C-15, C-16 |
| TM-14 | Serviço de logs | A-01, A-05, A-09; pessoas com acesso operacional | Information disclosure / Repudiation | Dados pessoais, tokens ou detalhes de cobrança podem ser coletados em logs e ficar acessíveis além do necessário; conteúdo, redaction, retenção e permissões não foram informados. Também pode haver lacuna de evidência para investigação. | 3 | 3 | Médio | C-13, C-15 |
| TM-15 | Feature futura de link público | A-03, A-11; dono do material; destinatário e terceiros | Information disclosure | Link encaminhado, persistente ou não revogável pode expor material a pessoas além do destinatário esperado. A feature ainda não existe e expiração, download/visualização e revogação estão em aberto. | 4 | 3 | Alto | C-14, C-15, C-16 |

### Justificativa das notas

- TM-01: impacto 5 porque uma conta tomada pode expor ou alterar conteúdo e dados associados; probabilidade 3 pela duração e armazenamento relatados do token e ausência de MFA, moderada pela falta de evidência de XSS/roubo efetivo.
- TM-02: impacto 5 pelo alcance administrativo; probabilidade 3 pela ausência de MFA e confiança no papel do token, sem presumir falha de assinatura ou chave comprometida.
- TM-03: impacto 5 porque pode atingir dados privados de várias pessoas; probabilidade 3 porque há muitos recursos e papéis, mas as verificações no servidor não foram descritas nem testadas.
- TM-04: impacto 4 por exposição de PDFs e possíveis dados de terceiros; probabilidade 5 porque a leitura pública do bucket é explicitamente descrita, não apenas hipotética.
- TM-05: impacto 4 por abuso de armazenamento/distribuição ou exposição; probabilidade 3 porque uploads são aceitos e a validação de conteúdo é desconhecida, mas não há evidência de abuso.
- TM-06: impacto 4 porque estado de cobrança e acesso premium podem ser alterados; probabilidade 3 porque os detalhes de webhook não foram fornecidos, sem afirmar ausência de assinatura.
- TM-07: impacto 4 pela possibilidade de vincular identidade/conta; probabilidade 2 porque depende da configuração não informada do fluxo OAuth e não há evidência de falha.
- TM-08: impacto 4 por tomada de conta; probabilidade 2 porque token único e expiração de uma hora são controles relatados, embora precisem ser verificados e não resolvam comprometimento do e-mail.
- TM-09: impacto 4 por indisponibilidade da plataforma; probabilidade 3 pela VM única, uploads grandes e limites não confirmados. Volume esperado é desconhecido, então a nota deve ser revisada após teste de carga autorizado.
- TM-10: impacto 4 porque dados de várias contas podem ser consultados; probabilidade 3 porque o acesso de suporte existe, mas o escopo e a revisão de permissões não foram informados.
- TM-11: impacto 3 por dificultar investigação e responsabilização; probabilidade 3 porque logs genéricos existem no cenário, mas cobertura de ações privilegiadas não foi confirmada.
- TM-12: impacto 5 porque acesso à VM pode expor segredos e afetar componentes concentrados; probabilidade 3 pela chave compartilhada e operação manual, sem evidência de comprometimento.
- TM-13: impacto 5 por possível perda prolongada de dados/serviço; probabilidade 3 porque há backup diário, mas no mesmo provedor e sem restauração testada.
- TM-14: impacto 3 por possível exposição de dados e redução de capacidade investigativa; probabilidade 3 porque conteúdo e permissões de logs são desconhecidos.
- TM-15: impacto 4 pela exposição de conteúdo compartilhado; probabilidade 3 como risco de design antes da implementação. A nota deve ser revista quando produto decidir comportamento e controles.

## Priorização

### Agora — antes de expor o MVP publicamente

1. **TM-04 (Crítico):** tornar o bucket privado e garantir que acesso a PDF passe por autorização ou URL temporária de escopo limitado. Não tratar o link do objeto como controle de acesso.
2. **TM-01/TM-02/TM-03 (Alto):** validar sessão e autorização no servidor; exigir MFA para contas privilegiadas; verificar acesso por recurso e papel, incluindo anotações, progresso, denúncias e endpoints administrativos.
3. **TM-12 (Alto):** remover a chave SSH compartilhada, individualizar acessos e restringir segredos; estabelecer revisão e rotação de credenciais.
4. **TM-05/TM-09 (Alto):** definir e testar limites de upload e requisição; restringir tipos e forma de entrega de arquivos; observar capacidade da VM e comportamento em carga.
5. **TM-06 (Alto):** confirmar como eventos de cobrança são autenticados e processados antes de conceder ou retirar acesso premium.
6. Resolver a divergência de prazo e definir responsáveis. A decisão de lançar deve considerar evidência dos controles, não apenas a conclusão de tarefas no backlog.

### Próximo ciclo

- TM-10/TM-11/TM-14: definir acesso mínimo para suporte, auditoria de ações privilegiadas, redaction, permissões e retenção de logs.
- TM-13: isolar backups conforme capacidade do time, definir RPO/RTO e executar restauração em ambiente controlado.
- TM-07/TM-08: validar configuração OAuth, recuperação de senha e ciclo de vida de sessão; corrigir o que os testes autorizados encontrarem.
- TM-09: medir carga esperada e revisar capacidade/limites; decidir proteções adicionais conforme risco e orçamento.

### Monitorar / decisão antes de habilitar

- TM-15: não lançar compartilhamento público até produto decidir escopo, expiração, revogação, download/visualização e tratamento de indexação; depois, rever impacto e probabilidade.
- TM-05: decidir se PDFs exigem moderação ou inspeção prévia, considerando dados de terceiros, custo operacional e experiência do usuário.
- TM-09: volume de lançamento e aplicabilidade da LGPD continuam lacunas; revisar prioridades quando conhecidos.

## Mitigações e controles

Status: **recomendado** = ainda não demonstrado como implantado; **validar** = existe descrição no cenário, mas não há evidência de funcionamento. Responsáveis são papéis sugeridos, não pessoas nomeadas. Prazos relativos ao lançamento dependem da resolução da divergência de calendário.

| ID | Ameaça | Tipo | Ação | Status | Responsável sugerido | Prazo | Evidência de conclusão |
|---|---|---|---|---|---|---|---|
| C-01 | TM-01, TM-02, TM-08 | Prevenção / detecção / resposta | Revisar o desenho de sessão; reduzir exposição e duração dos tokens; proteger a chave de assinatura; avaliar sessão revogável e armazenamento apropriado para SPA; monitorar padrões de login; manter procedimento para revogar sessões e rotacionar credenciais. Se adotar cookie, avaliar CSRF junto com `HttpOnly`, `Secure` e `SameSite`. | recomendado | Dev responsável por autenticação | Antes do lançamento | Decisão de arquitetura registrada; testes autorizados de expiração, logout, rotação e revogação; evidência de que token/segredo não aparece em logs. |
| C-02 | TM-01, TM-02, TM-08 | Prevenção / detecção / resposta | Exigir MFA para admin e, se possível, suporte; limitar tentativas de login e recuperação; alertar sobre padrões anormais; documentar bloqueio e recuperação de conta. | recomendado | Dev de autenticação + produto | MFA antes do lançamento; alertas no próximo ciclo | MFA obrigatório demonstrado para contas privilegiadas; teste de bloqueio/alerta; procedimento de recuperação aprovado. |
| C-03 | TM-02, TM-10 | Prevenção / detecção / resposta | Aplicar autorização no servidor e princípio de menor privilégio; separar papéis admin, instrutor e suporte; não confiar somente em papel antigo do token para ações sensíveis; revisar concessões de papel; permitir revogação rápida. | recomendado | Dev responsável por autorização + produto | Antes do lançamento | Matriz papel × ação aprovada; testes negativos por papel; histórico de concessão/revogação. |
| C-04 | TM-03 | Prevenção / detecção / resposta | Verificar propriedade/escopo em cada acesso a trilhas, materiais, comentários, anotações, progresso e denúncias; registrar tentativas negadas sem incluir dados sensíveis; conter e investigar acesso cruzado. | recomendado | Dev responsável pela API | Antes do lançamento | Testes automatizados autorizados com duas contas e papéis distintos; evidência de negação por recurso no servidor. |
| C-05 | TM-04 | Prevenção / detecção / resposta | Remover leitura pública do bucket; definir política privada; servir por endpoint autorizado ou URLs temporárias, curtas e restritas ao objeto; revisar objetos existentes; monitorar acessos; revogar exposição e notificar conforme avaliação de incidente. | recomendado | Dev de storage/infra + produto | Antes do lançamento público | Configuração do bucket revisada; teste autorizado confirma que acesso anônimo é negado e usuário autorizado acessa somente o objeto permitido; inventário dos objetos revisado. |
| C-06 | TM-05 | Prevenção / detecção / resposta | Validar tamanho, tipo real e conteúdo conforme risco; gerar nome interno; armazenar em quarentena até validação; limitar taxa e concorrência; servir PDFs com cabeçalhos seguros e sem execução de conteúdo ativo; decidir necessidade de antivírus/moderação. | recomendado | Dev de upload + produto | Controles básicos antes do lançamento; moderação decidida antes de aceitar conteúdo aberto | Testes de tipos inválidos, limites e entrega segura; política de moderação documentada; evidência de isolamento entre upload e publicação. |
| C-07 | TM-06 | Prevenção / detecção / resposta | Exigir validação criptográfica dos webhooks, idempotência e proteção contra repetição; validar estado/valor no servidor; reconciliar eventos com o gateway; alertar discrepâncias; permitir suspender processamento e corrigir estado. | recomendado | Dev responsável por pagamentos | Antes de habilitar cobrança recorrente | Teste autorizado de evento inválido/repetido; reconciliação documentada; segredo do webhook armazenado fora do código e com rotação definida. |
| C-08 | TM-07 | Prevenção / detecção / resposta | Validar emissor e `email_verified` do Google; usar proteções do fluxo OAuth adequadas (por exemplo, `state`/`nonce` e PKCE conforme o fluxo); exigir confirmação para vincular conta existente; registrar falhas e oferecer desvinculação/recuperação segura. | validar | Dev responsável por autenticação | Antes de habilitar login social no lançamento | Configuração e fluxo revisados; testes autorizados de associação e rejeição de identidade inválida; comportamento de vinculação documentado. |
| C-09 | TM-01, TM-05, TM-08, TM-09 | Prevenção / detecção / resposta | Confirmar a cobertura real do rate limit no Redis e definir limites para login, recuperação, API e upload por conta/IP; impor timeout, concorrência e quota; alertar saturação; ter procedimento para bloquear abuso sem bloquear todos os alunos. | validar | Dev de API/infra | Antes do lançamento; recalibrar após teste de carga | Limites documentados; testes autorizados demonstram bloqueio e recuperação; alertas e métricas observáveis. |
| C-10 | TM-02, TM-03, TM-10, TM-11 | Prevenção / detecção / resposta | Restringir o suporte aos dados necessários por chamado; proibir alteração de conteúdo se não necessária; exigir justificativa/contexto para consulta privilegiada; auditar ator, ação, alvo e horário; revisar acessos e desativar contas rapidamente. | recomendado | Produto + responsável por suporte + dev | Antes do lançamento | Matriz de acesso aprovada; teste de suporte sem acesso indevido; amostra de trilha de auditoria sem dados excessivos. |
| C-11 | TM-12 | Prevenção / detecção / resposta | Substituir chave SSH compartilhada por identidades individuais; restringir acesso à VM; revisar chaves periodicamente; retirar segredos do `.env` quando houver meio proporcional disponível, restringir permissões e rotacionar segredos; revisar mudanças de deploy e manter rollback. | recomendado | Dev de infraestrutura | Antes do lançamento público | Lista nominal de acessos; chave compartilhada removida; permissões de segredos verificadas; procedimento de rotação/rollback testado. |
| C-12 | TM-13 | Prevenção / detecção / resposta | Definir RPO/RTO; proteger backups com acesso separado do ambiente da aplicação; avaliar retenção/imutabilidade compatíveis com custo; monitorar falha de backup; executar restauração e registrar recuperação. | validar | Dev de infraestrutura + produto | Teste de restauração antes do lançamento | Restauração completa em ambiente controlado; tempo medido comparado ao RPO/RTO; permissões e retenção documentadas. |
| C-13 | TM-14 | Prevenção / detecção / resposta | Definir campos permitidos; excluir senhas, tokens, conteúdo privado e dados de cartão; restringir acesso e retenção; auditar acesso ao serviço; alertar sobre acesso anômalo e preservar evidências de incidente. | validar | Dev de infraestrutura + responsável por privacidade/produto | Regras antes do lançamento; revisão no próximo ciclo | Amostra de logs revisada sem segredos; política de acesso/retenção aprovada; teste de acesso por papel. |
| C-14 | TM-15 | Prevenção / detecção / resposta | Antes de desenvolver o link público, decidir escopo e público; usar token aleatório não enumerável, expiração configurável, revogação pelo dono, permissão mínima, rate limit e aviso claro; permitir desativar links e investigar abuso. | recomendado | Produto + dev responsável pela feature | Antes de implementar/habilitar a feature | Decisões de produto registradas; critérios de aceite e testes de expiração, revogação, escopo e acesso anônimo aprovados. |
| C-15 | TM-04, TM-05, TM-06, TM-09, TM-11, TM-12, TM-13, TM-14, TM-15 | Detecção | Criar alertas proporcionais para falhas de login, mudanças de papel, ações administrativas, falhas de webhook/backup, saturação e padrão anormal de acesso a PDFs; evitar conteúdo sensível nos alertas. | recomendado | Dev de infraestrutura + responsáveis de domínio | Próximo ciclo; sinais críticos antes do lançamento | Alertas de teste recebidos pelo responsável; runbook associado; falso positivo e dado coletado revisados. |
| C-16 | TM-01, TM-02, TM-03, TM-04, TM-05, TM-06, TM-07, TM-08, TM-09, TM-10, TM-12, TM-13, TM-15 | Resposta | Preparar resposta curta para tomada de conta, exposição de PDF, fraude de cobrança e comprometimento da VM: quem decide, como revogar sessões/links/chaves, pausar integração, preservar evidências, restaurar serviço e comunicar afetados conforme avaliação. | recomendado | Produto + responsável técnico | Antes do lançamento público | Runbook acessível; exercício de mesa com responsáveis; ações de contenção e canais de escalonamento definidos. |

## Risco residual

Não há controles declarados como implantados **e verificados** neste exercício. Os controles descritos no cenário foram tratados como relatos e precisam de evidência. Portanto, a coluna “risco residual atual” abaixo mantém a avaliação do estado descrito; nenhuma recomendação ainda não implantada reduz a nota. Após implementar e testar controles, reavaliar cada ameaça. Nenhum risco foi registrado como aceito.

| ID | Impacto residual | Probabilidade residual | Risco residual atual | Controles considerados | Aceito por | Justificativa | Revisar em |
|---|---:|---:|---|---|---|---|---|
| TM-01 | 5 | 3 | Alto | Nenhum verificado; C-01/C-02/C-09/C-16 são recomendações | Não informado; sem aceitação registrada | Sessão longa, sem MFA e sem revogação antecipada estão descritas, mas não testadas. | Antes do lançamento e após mudança de autenticação/incidente |
| TM-02 | 5 | 3 | Alto | Nenhum verificado; C-01/C-02/C-03/C-10/C-16 | Não informado; sem aceitação registrada | Controles de papel e MFA não têm evidência de validação. | Antes do lançamento e após mudança de papéis |
| TM-03 | 5 | 3 | Alto | Nenhum verificado; C-04/C-10/C-16 | Não informado; sem aceitação registrada | Autorização por recurso não informada nem testada. | Antes do lançamento e após novo endpoint/recurso |
| TM-04 | 4 | 5 | Crítico | Nenhum verificado; C-05/C-15/C-16 | Não informado; sem aceitação registrada | Leitura pública é o estado descrito; recomendação ainda não conta como redução. | Imediatamente após tornar bucket privado e antes do lançamento |
| TM-05 | 4 | 3 | Alto | Nenhum verificado; C-06/C-09/C-15/C-16 | Não informado; sem aceitação registrada | Validação relatada limita extensão e tamanho; inspeção/entrega não confirmadas. | Antes do lançamento e após mudança no fluxo de upload |
| TM-06 | 4 | 3 | Alto | Nenhum verificado; C-07/C-15/C-16 | Não informado; sem aceitação registrada | Assinatura, idempotência e reconciliação não foram informadas. | Antes de cobrança real e após mudança no gateway |
| TM-07 | 4 | 2 | Alto | Nenhum verificado; C-08/C-16 | Não informado; sem aceitação registrada | Risco condicional à configuração OAuth desconhecida. | Antes de habilitar login Google |
| TM-08 | 4 | 2 | Alto | Nenhum verificado; C-01/C-02/C-09/C-16 | Não informado; sem aceitação registrada | Token único e expiração são relatados, sem evidência de teste nem revogação de sessões. | Antes do lançamento e após mudança de recuperação |
| TM-09 | 4 | 3 | Alto | Nenhum verificado; C-09/C-15/C-16 | Não informado; sem aceitação registrada | Rate limit é mencionado, mas cobertura e capacidade são desconhecidas. | Após teste de carga e antes de ampliar tráfego |
| TM-10 | 4 | 3 | Alto | Nenhum verificado; C-03/C-10/C-16 | Não informado; sem aceitação registrada | Escopo de suporte e revisão de acessos não informados. | Antes do lançamento e revisão periódica de acesso |
| TM-11 | 3 | 3 | Médio | Nenhum verificado; C-10/C-15 | Não informado; sem aceitação registrada | Logs de acesso/erro existem no relato; auditoria administrativa não confirmada. | Antes do lançamento e após ação privilegiada relevante |
| TM-12 | 5 | 3 | Alto | Nenhum verificado; C-11/C-15/C-16 | Não informado; sem aceitação registrada | Chave compartilhada, `.env` e deploy manual são descritos; controles compensatórios não informados. | Antes do lançamento e após mudança operacional/incidente |
| TM-13 | 5 | 3 | Alto | Nenhum verificado; C-12/C-15/C-16 | Não informado; sem aceitação registrada | Backup diário existe no relato, mas restauração não foi testada. | Após teste de restauração e em cada mudança de backup |
| TM-14 | 3 | 3 | Médio | Nenhum verificado; C-13/C-15 | Não informado; sem aceitação registrada | Conteúdo, permissões e retenção de logs são desconhecidos. | Após revisão dos logs e mudança de retenção/provedor |
| TM-15 | 4 | 3 | Alto, antes de habilitar | Nenhum verificado; C-14/C-15/C-16 | Não informado; sem aceitação registrada | Feature futura sem decisões de expiração, revogação ou escopo. Não habilitar enquanto isso estiver em aberto. | Antes de implementar e antes de habilitar compartilhamento |

## Lacunas e próximos passos

1. Resolver a data de lançamento conflitante e confirmar se haverá acesso público, ambiente de staging e tempo para corrigir bloqueadores.
2. Validar em configuração/testes autorizados as regras de autorização por recurso, sessão/JWT, armazenamento do token, MFA, logout e revogação.
3. Confirmar permissões reais do bucket e inventariar os PDFs já armazenados; definir conteúdo privado, público e tratamento de dados de terceiros.
4. Confirmar proteção de upload e download: validação de conteúdo, quarentena, limites, cabeçalhos de entrega e necessidade de moderação/antivírus.
5. Confirmar OAuth (emissor, e-mail verificado, `state`/`nonce`, PKCE conforme fluxo e associação de contas) e recuperação de senha (limites, enumeração, uso único, invalidação de sessões).
6. Confirmar o fluxo de pagamento: autenticação de webhook, idempotência, replay, reconciliação e tratamento de falha; não usar dados de cartão no StudyHub.
7. Definir escopo de suporte, matriz de papéis, auditoria de ações administrativas e procedimento para remoção/revisão de privilégios.
8. Confirmar limites de rate limit já configurados, volume esperado e capacidade; realizar teste de carga somente em ambiente próprio/autorizado.
9. Substituir acesso SSH compartilhado, restringir e rotacionar segredos, revisar deploy/rollback e permissões da VM.
10. Definir retenção e exclusão de dados, escopo de logs, RPO/RTO e proteção dos backups; testar restauração antes de depender dela.
11. Confirmar aplicabilidade e obrigações da LGPD com orientação apropriada; este modelo não determina conformidade.
12. Registrar quem aceita cada risco residual, justificativa e data de revisão, caso algum risco permaneça aberto. Revisar o modelo quando houver nova integração, mudança de autenticação/autorização, compartilhamento público, incidente ou alteração importante de arquitetura.
