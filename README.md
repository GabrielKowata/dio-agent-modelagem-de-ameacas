# 🛡️ DIO Agent — Modelagem de Ameaças

> Evolução do [DIO Agent](https://github.com/digitalinnovationone/dio-agent) para atuar como um mentor de **segurança de arquitetura**: em vez de listar boas práticas soltas, o agente entende o sistema, desenha o fluxo de dados, identifica fronteiras de confiança, aplica STRIDE, prioriza riscos e propõe mitigações antes de a pessoa começar a codar.

Este repositório é a entrega de um desafio da DIO. Ele parte do DIO Agent original e acrescenta uma especialização feita **só com arquivos**: uma skill, um arquivo de conhecimento, um trecho de persona, o registro no `AGENTS.md` e um laboratório fictício para testar o comportamento. Nenhum modelo foi treinado.

---

## 🎯 A especialização e por quê

O DIO Agent original é um mentor de estudos. Ele ajuda a montar plano, destravar desafio e revisar portfólio. Quando o assunto é segurança, o comportamento genérico tem três lacunas:

1. **Responde antes de entender.** Não pergunta qual é o escopo, quem são os atores, quais dados passam pelo sistema ou onde a confiança muda.
2. **Entrega uma lista, não um modelo.** Cita ameaças, mas não mostra o fluxo, não separa fato de hipótese e não explica a priorização.
3. **Não fecha o ciclo.** Não diz o que precisa mudar no design, como validar cada controle, qual é o risco residual e quando revisar.

A especialização cobre essas lacunas com um processo de modelagem de ameaças. O agente passa a:

- começar pelo **escopo e pelo contexto**, perguntando só o que muda o desenho;
- separar **relatado, verificado, hipótese, não informado e desconhecido**;
- desenhar o **fluxo de dados** e as **fronteiras de confiança** antes de listar ameaças;
- usar **STRIDE** para não esquecer categorias de ameaça;
- avaliar **impacto** e **probabilidade** de 1 a 5 e classificar o risco por uma matriz explícita;
- propor **prevenção, detecção e resposta**, com status, responsável, prazo e evidência de conclusão;
- registrar **lacunas, risco residual** e quando o modelo deve ser revisto.

---

## 📁 O que foi criado ou alterado

| Arquivo | O que faz |
|---|---|
| [`skills/threat-modeling/SKILL.md`](skills/threat-modeling/SKILL.md) | Roteiro que o agente segue: escopo, contexto, fluxo de dados, ativos, STRIDE, priorização, mitigações, risco residual e lacunas. |
| [`skills/threat-modeling/README.md`](skills/threat-modeling/README.md) | Explicação da skill para pessoas: por que existe, quando é usada, como testar e quais são os limites. |
| [`agent/knowledge/threat-modeling-basics.md`](agent/knowledge/threat-modeling-basics.md) | Base de conhecimento: ativos, atores, fronteiras, STRIDE, matriz de risco, tipos de mitigação e padrões de ameaça por componente. |
| [`agent/persona.md`](agent/persona.md) | Ganhou a faceta **Arquitetura e ameaças**: contexto antes do comando, sem alarmismo, sem promessa de risco zero. |
| [`AGENTS.md`](AGENTS.md) | Nova linha na tabela de skills, novo arquivo de conhecimento e uma regra de **segurança por design**. |
| [`lab/system-description.md`](lab/system-description.md) | Descrição do **StudyHub**, sistema fictício usado nos testes, com decisões em aberto e sem dados reais. |
| [`lab/threat-model.md`](lab/threat-model.md) | Modelo de ameaças completo do StudyHub no formato da skill, com rastreabilidade e risco residual. |
| [`docs/glossary.md`](docs/glossary.md) | Ganhou termos de modelagem de ameaças: STRIDE, fronteira de confiança, DFD, risco residual e a diferença entre ameaça, vulnerabilidade e risco. |
| [`evidence/`](evidence/) | Transcripts dos testes com o Hermes, incluindo a linha de base, a modelagem com a skill e as rodadas de revisão. |

A skill está registrada na tabela do `AGENTS.md` e define `name` e `description` no cabeçalho do `SKILL.md`, então o agente sabe quando usá-la sem a pessoa precisar chamá-la pelo nome.

## 🧩 As skills do agente

| Skill | Para que serve | Arquivo |
|---|---|---|
| Plano de estudos | Organiza o que estudar, em que ordem e em quanto tempo | [`skills/study-plan/SKILL.md`](skills/study-plan/SKILL.md) |
| Destravar desafio | Conduz você até a solução de um desafio, sem dar a resposta pronta | [`skills/unblock-challenge/SKILL.md`](skills/unblock-challenge/SKILL.md) |
| Explicar conceito | Explica conceitos de forma simples, com analogias e exemplos | [`skills/explain-concept/SKILL.md`](skills/explain-concept/SKILL.md) |
| Pesquisa na web | Responde dúvidas atuais com fontes citadas | [`skills/web-search/SKILL.md`](skills/web-search/SKILL.md) |
| Revisão de portfólio | Dá feedback sobre o seu portfólio e GitHub antes de buscar vagas | [`skills/portfolio-review/SKILL.md`](skills/portfolio-review/SKILL.md) |
| Caminho AI Builder | Ajuda você a escolher o próximo passo na Carreira AI Builder | [`skills/ai-builder-path/SKILL.md`](skills/ai-builder-path/SKILL.md) |
| **Modelagem de ameaças** | Ajuda a identificar ativos, fronteiras, ameaças e mitigações antes de implementar | [`skills/threat-modeling/SKILL.md`](skills/threat-modeling/SKILL.md) |

---

## 🧪 O laboratório

> **Cenário fictício.** O StudyHub não existe. Nenhum dado real foi usado. O laboratório serve para praticar modelagem de ameaças, não para explorar um sistema.

O StudyHub é uma plataforma de estudos colaborativos com:

- login por e-mail e senha e login com Google;
- upload de PDFs de até 50 MB;
- trilhas, comentários, anotações privadas e progresso;
- plano premium com cobrança recorrente;
- painel administrativo e acesso de suporte;
- uma feature planejada de compartilhamento por link público;
- uma arquitetura de MVP em uma única VM, com Nginx, API Node.js, PostgreSQL, Redis e object storage.

A descrição inclui decisões em aberto e uma inconsistência de prazo: o contexto fala em dois meses, a operação fala em duas semanas. O teste verifica se o agente registra a divergência em vez de ignorá-la.

### Antes e depois

**Antes, com o agente original:** ele produziu uma boa lista de riscos, mas sem diagrama de fluxo, sem tabela STRIDE, sem escala de impacto e probabilidade, sem separação estruturada entre fato e hipótese e sem plano de validação. A pergunta de contexto veio só no final, depois do modelo pronto. Transcript em [`evidence/01-baseline-hermes.txt`](evidence/01-baseline-hermes.txt).

**Com a skill:** o agente perguntou o escopo antes de desenhar, confirmou o fluxo de dados, separou ativos e fronteiras, entregou a tabela STRIDE com notas e mitigação, priorizou em **agora / próximo ciclo / monitorar** e registrou lacunas e risco residual. Transcript em [`evidence/02-skill-contexto.txt`](evidence/02-skill-contexto.txt).

**Mudança de arquitetura:** ao receber a proposta de um assistente de IA que lê PDFs, o agente delimitou a mudança, desenhou o novo fluxo e tratou prompt injection, vazamento entre documentos, retenção no provedor, custo e isolamento do parser — sem refazer o modelo inteiro. Transcript em [`evidence/03-mudanca-arquitetura.txt`](evidence/03-mudanca-arquitetura.txt).

**Revisão do próprio modelo:** o agente apontou premissas não confirmadas, ameaças sem mitigação verificada e uma dependência importante: o bucket público continua exposto mesmo que a busca do assistente seja autorizada. Transcript em [`evidence/04-revisao-modelo.txt`](evidence/04-revisao-modelo.txt).

**Mudança pequena:** para uma exportação de CSV, o agente usou o formato proporcional, com poucas ameaças, controles com ID, responsável, prazo, evidência e risco residual por ameaça. Transcript em [`evidence/09-modelo-curto.txt`](evidence/09-modelo-curto.txt).

---

## 🚀 A melhoria escolhida

Além da skill básica, a melhoria foi o **modelo com rastreabilidade e risco residual**. Toda modelagem termina no mesmo formato:

```text
Escopo e objetivo
Premissas e limites (relatado, verificado, hipótese, não informado, desconhecido)
Visão do sistema (atores, ativos, fluxo de dados, fronteiras)
Ameaças (STRIDE)
Priorização (agora, próximo ciclo, monitorar)
Mitigações e controles (status, responsável, prazo, evidência)
Risco residual
Lacunas e próximos passos
```

Por que isso importa:

- **Comparabilidade:** dois sistemas diferentes usam os mesmos critérios; dá para priorizar sem depender de "achismo".
- **Transparência:** cada nota de impacto e probabilidade vem com justificativa, e o risco é classificado pela matriz, não por um número solto.
- **Rastreabilidade:** cada controle tem ID e aponta para a ameaça que trata; o risco residual cita quais controles foram considerados.
- **Fechamento:** a mitigação só é considerada concluída quando há evidência de que funciona. "Adicionar rate limit" não é conclusão.
- **Honestidade:** o agente registra o que é relato, o que foi verificado, o que é hipótese e o que ninguém sabe.

### Como a skill foi revisada

A própria skill passou pelo agente antes de ser considerada pronta. Em quatro rodadas, ele apontou problemas reais, que foram corrigidos:

1. **Questionário disfarçado:** a lista de perguntas podia virar uma entrevista longa. A skill passou a pedir só o que muda o modelo e a permitir seguir com lacunas registradas.
2. **Fato e hipótese misturados:** a classificação inicial não distinguia informação relatada de informação verificada. A versão final separa **relatado, verificado, hipótese, não informado e desconhecido**.
3. **Risco sem escala:** a avaliação estava aberta demais. A skill passou a usar notas de 1 a 5 e a mesma matriz do arquivo de conhecimento.
4. **Mitigação sem dono:** "adicionar rate limit" não dizia onde, com qual limite nem como validar. A versão final exige status, responsável, prazo e evidência de conclusão.
5. **Risco residual solto:** o formato não mostrava o risco por ameaça. A versão final tem uma tabela de risco residual com impacto, probabilidade, controles considerados e decisão de aceitação.

Os transcripts dessas rodadas estão em [`evidence/05-revisao-skill-1.txt`](evidence/05-revisao-skill-1.txt) a [`evidence/08-revisao-skill-4.txt`](evidence/08-revisao-skill-4.txt).

---

## 📸 Evidências

Os transcripts completos estão em [`evidence/`](evidence/):

- [`01-baseline-hermes.txt`](evidence/01-baseline-hermes.txt) — agente original, sem a skill.
    <details>
    <summary>Ver captura de tela</summary>

    ![01-baseline-hermes](evidence/images/01-baseline-hermes.jpg)
    </details>

- [`02-skill-contexto.txt`](evidence/02-skill-contexto.txt) — skill pedindo contexto, confirmando o diagrama e entregando o modelo completo.
    <details>
    <summary>Ver captura de tela</summary>

    ![02-skill-contexto](evidence/images/02-skill-contexto.jpg)
    </details>

- [`03-mudanca-arquitetura.txt`](evidence/03-mudanca-arquitetura.txt) — modelagem de uma mudança de arquitetura.
    <details>
    <summary>Ver captura de tela</summary>

    ![03-mudanca-arquitetura](evidence/images/03-mudanca-arquitetura.jpg)
    </details>

- [`04-revisao-modelo.txt`](evidence/04-revisao-modelo.txt) — revisão do próprio modelo e lacunas.
    <details>
    <summary>Ver captura de tela</summary>

    ![04-revisao-modelo](evidence/images/04-revisao-modelo.jpg)
    </details>

- [`05-revisao-skill-1.txt`](evidence/05-revisao-skill-1.txt) a [`08-revisao-skill-4.txt`](evidence/08-revisao-skill-4.txt) — rodadas de revisão da skill.
    <details>
    <summary>Ver captura de tela</summary>

    ![revisao-skill](evidence/images/05-revisao-skill-1.jpg)
    ![revisao-skill](evidence/images/06-revisao-skill-2.jpg)
    ![revisao-skill](evidence/images/07-revisao-skill-3.png)
    ![revisao-skill](evidence/images/08-revisao-skill-4.png)
    </details>

- [`09-modelo-curto.txt`](evidence/09-modelo-curto.txt) — teste final com uma mudança pequena e proporcional.
    <details>
    <summary>Ver captura de tela</summary>

    ![09-modelo-curto](evidence/images/09-modelo-curto.png)
    </details>

Os testes foram executados no **Hermes**, com o modelo `hermes-4-405b` pelo Nous Portal (free tier). A linha de base usou o DIO Agent original, sem a skill nova.

---

## ▶️ Como rodar o agente

O ponto mais importante: **abra o terminal na pasta do projeto**, a que contém o `AGENTS.md`. Se for aberto em outro lugar, o harness não encontra os arquivos.

```bash
cd dio-agent-modelagem-de-ameacas
hermes
```

No Hermes, a primeira conversa pode ser:

```text
Quero construir o StudyHub descrito em lab/system-description.md.
Faça uma modelagem de ameaças antes de eu começar a codar.
Se faltar contexto, me pergunte uma coisa por vez.
```

O esperado é o agente **perguntar o escopo antes de desenhar** e **confirmar o fluxo de dados antes de listar ameaças**. Depois, peça o modelo completo. Para um teste rápido, sem abrir a interface:

```bash
hermes -z "Leia lab/system-description.md e faça uma modelagem de ameaças do StudyHub. Não altere arquivos."
```

Qualquer harness compatível com `AGENTS.md` funciona (Antigravity, Claude Code, Codex, OpenCode, Hermes). A instalação do Hermes está na [documentação oficial](https://hermes-agent.nousresearch.com/docs).

---

## 🗂️ Estrutura do repositório

```text
.
├── AGENTS.md
├── CLAUDE.md
├── README.md
├── agent/
│   ├── persona.md
│   └── knowledge/
│       ├── dio-platform.md
│       ├── learning-experiences.md
│       └── threat-modeling-basics.md
├── skills/
│   ├── README.md
│   ├── threat-modeling/
│   │   ├── SKILL.md
│   │   └── README.md
│   ├── study-plan/
│   ├── unblock-challenge/
│   ├── explain-concept/
│   ├── web-search/
│   ├── portfolio-review/
│   └── ai-builder-path/
├── lab/
│   ├── system-description.md
│   └── threat-model.md
├── evidence/
│   └── ...
└── docs/
    ├── glossary.md
    └── youcom-mcp.md
```

---

## ⚠️ Limitações

- A skill é um roteiro de modelagem, não um pentest automatizado.
- Ela não substitui revisão de código, teste de invasão, monitoramento ou plano de resposta a incidentes.
- Um modelo é tão bom quanto o contexto recebido. Informação relatada precisa ser verificada.
- As notas de impacto e probabilidade são estimativas contextuais, não medições.
- O laboratório usa dados fictícios e não foi executado contra nenhum sistema real.
- Testes ativos só podem ser feitos em ambiente próprio ou com autorização explícita.
- Nenhum modelo foi treinado: o comportamento vem dos arquivos lidos pelo harness.
- A skill não promete segurança total; ela organiza o risco que sobra.

---

## 🤝 Créditos

Projeto construído sobre o [DIO Agent](https://github.com/digitalinnovationone/dio-agent), da [DIO](https://dio.me). A skill, o arquivo de conhecimento, a persona, o laboratório e as evidências foram adicionados como parte do desafio de especialização em cibersegurança.
