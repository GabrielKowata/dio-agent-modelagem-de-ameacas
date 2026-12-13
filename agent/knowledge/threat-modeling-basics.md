# Fundamentos de modelagem de ameaças

Este arquivo reúne o conhecimento que o DIO Agent usa para conduzir uma modelagem de ameaças com vocabulário correto e sem transformar segurança em uma lista genérica. Ele complementa a skill [`threat-modeling`](../../skills/threat-modeling/SKILL.md).

## O que é modelagem de ameaças

Modelagem de ameaças é o processo de olhar para um sistema — antes ou durante a construção — e perguntar:

- O que estamos construindo?
- O que pode dar errado?
- O que vamos fazer a respeito?
- Como saberemos se o modelo continua válido?

É uma atividade de **design**, não de teste. O objetivo não é provar que o sistema é seguro, e sim reduzir incerteza, organizar riscos e tomar decisões melhores enquanto a mudança ainda é barata.

## Conceitos essenciais

- **Ativo:** algo que tem valor e precisa ser protegido (dados, contas, dinheiro, reputação, disponibilidade).
- **Ator:** quem interage com o sistema (usuário, admin, serviço interno, atacante, terceiro).
- **Fronteira de confiança:** linha onde o nível de confiança muda. Exemplos: navegador ↔ API, API ↔ banco, aplicação ↔ provedor externo, admin ↔ usuário comum.
- **Superfície de ataque:** conjunto de pontos pelos quais alguém pode tentar entrar ou interferir.
- **Ameaça:** algo que pode acontecer e causar dano (um atacante roubar uma sessão, um upload derrubar o serviço).
- **Vulnerabilidade:** a falha concreta que permite a ameaça se concretizar (uma query concatenada, um bucket público).
- **Risco:** combinação da probabilidade de a ameaça se concretizar com o impacto sobre o ativo.
- **Controle:** medida que reduz a probabilidade ou o impacto (autenticação, autorização, validação, criptografia, rate limit, log, backup).
- **Risco residual:** o risco que sobra depois dos controles. Todo sistema tem algum.

## A diferença que muita gente confunde

| Conceito | Pergunta | Exemplo |
|---|---|---|
| Ameaça | O que pode acontecer? | Alguém assumir a conta de outro usuário |
| Vulnerabilidade | Qual falha permite isso? | Sessão previsível ou ausência de verificação de autorização |
| Risco | Quão provável e qual o impacto? | Alta probabilidade e impacto alto se houver dados pessoais |
| Controle | O que reduz isso? | Token forte, expiração, verificação de dono do recurso, MFA |

Uma ameaça pode existir sem vulnerabilidade conhecida. Uma vulnerabilidade pode existir sem uma ameaça relevante no contexto. Risco depende do ativo e do ambiente.

## STRIDE

STRIDE é um catálogo de categorias de ameaça. Ele ajuda a não esquecer ângulos diferentes, mas não é obrigatório preencher todas as categorias em todos os elementos.

| Letra | Categoria | Pergunta típica | Exemplo |
|---|---|---|---|
| **S** | Spoofing | Alguém pode se passar por outro? | Token de sessão roubado; webhook sem assinatura |
| **T** | Tampering | Alguém pode alterar dados ou código? | Parâmetro de preço alterado; upload que sobrescreve arquivo |
| **R** | Repudiation | Alguém pode negar uma ação? | Falta de log de auditoria em operação administrativa |
| **I** | Information disclosure | Alguém pode ver o que não deveria? | IDOR; bucket público; erro que revela stack |
| **D** | Denial of service | Alguém pode derrubar ou esgotar o serviço? | Upload gigante; ausência de rate limit no login |
| **E** | Elevation of privilege | Alguém pode ganhar mais poder? | Usuário comum acessa painel admin; troca de tenant |

## Elementos de um fluxo de dados

Um diagrama de fluxo de dados (DFD) simples costuma ter:

- **Entidade externa:** pessoa ou sistema fora do controle do sistema modelado.
- **Processo:** transformação de dados (API, worker, job).
- **Armazenamento:** onde os dados repousam (banco, object storage, cache, log).
- **Fluxo:** o caminho dos dados entre os elementos.
- **Fronteira de confiança:** onde a confiança muda.

Não é preciso um diagrama bonito. O valor está em tornar explícito o que estava na cabeça das pessoas.

## Priorização de risco

Uma forma simples e defensável:

- **Impacto (1–5):** o que acontece se a ameaça se concretizar? Considere confidencialidade, integridade, disponibilidade, número de afetados e efeito no negócio.
- **Probabilidade (1–5):** quão fácil é explorar? Considere exposição, privilégios, complexidade, controles existentes e conhecimento necessário.
- **Risco:** combine os dois em uma matriz.

| Impacto \ Probabilidade | Baixa (1–2) | Média (3) | Alta (4–5) |
|---|---|---|---|
| Alto (4–5) | Alto | Alto | Crítico |
| Médio (3) | Médio | Médio | Alto |
| Baixo (1–2) | Baixo | Baixo | Médio |

A nota é um apoio à conversa. Explique sempre o porquê. Um "crítico" sem justificativa não ajuda ninguém a decidir.

## Tipos de mitigação

- **Preventiva:** reduz a chance de a ameaça acontecer (autorização no servidor, consulta parametrizada, validação, menor privilégio).
- **Detectiva:** ajuda a perceber quando algo acontece (log de auditoria, alerta, monitoramento, trilha de acesso).
- **Corretiva / resposta:** reduz o dano depois do incidente (contenção, revogação de sessão, backup, plano de recuperação).

Defesa em profundidade combina camadas. Se uma falhar, a outra ainda reduz o impacto.

## Padrões de ameaça por componente

### Autenticação

- Força bruta e credential stuffing.
- Recuperação de senha fraca ou previsível.
- Sessão que não expira, token em local inseguro, fixation.
- OAuth com redirect URI permissivo ou state ausente.
- MFA que pode ser contornado.

### Autorização

- IDOR: trocar o ID na requisição e acessar recurso de outro usuário.
- Verificação só na interface, não no servidor.
- Falta de checagem de papel (admin, instrutor, aluno).
- Tenant isolation fraco em sistemas multi-tenant.

### Upload e conteúdo

- Arquivo malicioso, tipo declarado diferente do real.
- Nome de arquivo com path traversal.
- Conteúdo servido como HTML/JS em vez de download.
- Tamanho ilimitado e esgotamento de disco.
- Arquivo privado acessível por URL pública.

### API e integrações

- Webhook sem assinatura ou sem validação de origem.
- SSRF: aplicação busca URL fornecida pelo usuário.
- Exposição de campos internos na resposta.
- Rate limit ausente.
- Chave de API no frontend.

### Banco e armazenamento

- Consulta concatenada.
- Permissão ampla para o usuário da aplicação.
- Backup sem proteção.
- Dados sensíveis em log ou cache.
- Retenção indefinida.

### Administração e operação

- Painel admin exposto sem MFA.
- Ação administrativa sem trilha de auditoria.
- Acesso de suporte sem controle.
- Segredo em repositório ou variável pública.
- Dependência desatualizada.

### Assistentes e recursos de IA (LLM)

- Prompt injection via documentos, comentários ou entradas externas.
- Vazamento entre usuários em histórico, cache ou índice vetorial (RAG) compartilhado.
- Excesso de privilégios: modelo com acesso a ferramentas, banco ou rede sem restrição.
- Saída do modelo renderizada como HTML/conteúdo ativo ou resposta inventada sem verificação.
- Retenção indevida de prompts e documentos em provedor externo ou logs de telemetria.
- Exaustão de inferência e custo por falta de limites de tamanho, taxa e concorrência.

## Perguntas que ajudam a destravar

- Quem são os atores e o que cada um pode fazer?
- Qual é o pior resultado realista para o negócio?
- Onde a confiança muda?
- O que acontece se esse dado vazar, for alterado ou ficar indisponível?
- Quem pode se beneficiar de abusar desse fluxo?
- Qual controle já existe e qual é só promessa?
- O que não sabemos e precisamos confirmar?
- O que faríamos nos primeiros 10 minutos de um incidente?

## Limitações

- Um modelo é uma fotografia do entendimento atual; ele envelhece.
- Premissas erradas produzem um modelo errado.
- Modelagem não substitui teste, revisão de código, pentest ou monitoramento.
- Não existe risco zero. O objetivo é risco conhecido, priorizado e aceito.
- Em sistemas já em produção, o modelo aponta hipóteses; a validação exige autorização e cuidado.

## Glossário rápido

| Termo | Em uma frase |
|---|---|
| DFD | Diagrama de fluxo de dados |
| STRIDE | Catálogo de categorias de ameaça |
| Fronteira de confiança | Onde o nível de confiança muda |
| Superfície de ataque | Pontos de entrada e interação |
| IDOR | Acesso direto a objeto por ID sem checar o dono |
| SSRF | Servidor induzido a fazer requisições a destinos internos |
| Rate limit | Limite de requisições por período |
| Menor privilégio | Dar só o acesso necessário |
| Defesa em profundidade | Várias camadas de controle |
| Risco residual | O que sobra depois dos controles |
