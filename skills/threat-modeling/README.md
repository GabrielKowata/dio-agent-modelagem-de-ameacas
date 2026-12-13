# Skill: Modelagem de ameaças

Esta pasta ensina o DIO Agent a fazer modelagem de ameaças antes de o sistema ser construído ou alterado. O guia que o agente segue está em [`SKILL.md`](SKILL.md). Este README explica a skill para pessoas.

## Por que ela existe

A maioria dos times só pensa em segurança quando algo quebra ou quando o pentest aponta uma falha. Modelagem de ameaças é o contrário: é uma conversa de **design**, feita antes do código, para descobrir o que pode dar errado enquanto ainda é barato mudar.

Um agente genérico, quando ouve "quais são os riscos?", tende a despejar uma lista de boas práticas. Esta skill faz o agente:

- entender atores, ativos, fluxos, fronteiras e exposição;
- desenhar o sistema antes de opinar;
- usar STRIDE para não esquecer categorias de ameaça;
- separar ameaça, vulnerabilidade e risco;
- priorizar por impacto e probabilidade;
- propor mitigação preventiva, detectiva e de resposta;
- registrar hipóteses, lacunas e risco residual.

Em um fluxo completo de segurança, ela complementa a análise de vulnerabilidades: uma olha para o que ainda vai ser construído; a outra, para o que já existe.

## Quando o agente usa

A skill entra quando a pessoa pede algo como:

- "Vou construir um app com login e upload. Quais riscos devo considerar?"
- "Estou mudando a arquitetura para incluir um gateway de pagamento. Modele as ameaças."
- "Quero revisar o design antes de começar a codar."
- "Quais são as fronteiras de confiança deste sistema?"
- "Me ajude a priorizar as ameaças do meu MVP."

O gatilho está na `description` do `SKILL.md` e na tabela do [`AGENTS.md`](../../AGENTS.md). A pessoa não precisa chamar a skill pelo nome.

## O processo em uma olhada

1. **Escopo e objetivo** — o que será modelado e qual decisão o modelo apoia.
2. **Contexto** — atores, ativos, dados, entradas, saídas, armazenamentos, autenticação, exposição e restrições. Cada informação vira **relatado**, **verificado**, **hipótese**, **não informado** ou **desconhecido**.
3. **Fluxo de dados** — diagrama Mermaid com entidades, processos, armazenamentos e fronteiras de confiança.
4. **Ativos e objetivos** — o que proteger em confidencialidade, integridade e disponibilidade.
5. **STRIDE** — ameaças por elemento e por fronteira: spoofing, tampering, repudiation, information disclosure, denial of service, elevation of privilege.
6. **Priorização** — impacto e probabilidade de 1 a 5, com justificativa e matriz categórica.
7. **Mitigações** — prevenção, detecção e resposta, cada controle com status, responsável, prazo e evidência de conclusão.
8. **Lacunas** — premissas, o que falta confirmar, risco residual por ameaça e quando revisar.
9. **Documento final** — sempre no mesmo formato, para comparar versões e acompanhar decisões.

Para mudanças pequenas, a skill permite um modelo curto: escopo em uma frase, fluxo textual, 3 a 5 ameaças e as principais decisões. O processo encolhe, mas o contexto e as lacunas continuam explícitos.

## Formato do documento

O agente fecha a modelagem com estas seções:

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

O formato fixo é a melhoria escolhida neste projeto: ele obriga o agente a mostrar o raciocínio, separar o que é fato do que é premissa e entregar um plano acionável em vez de uma lista solta.

## Como testar

O cenário de laboratório está em [`lab/system-description.md`](../../lab/system-description.md). Ele descreve o **StudyHub**, uma plataforma fictícia de estudos, sem dados reais.

### 1. Modelagem de um sistema novo

Com o projeto aberto no harness, peça:

```text
Quero construir o StudyHub descrito em lab/system-description.md.
Faça uma modelagem de ameaças antes de eu começar a codar.
Se faltar contexto, me pergunte uma coisa por vez.
```

O esperado é o agente perguntar o que falta **antes** de desenhar, confirmar o fluxo de dados e só então listar as ameaças. Depois, ele deve entregar o diagrama e a tabela STRIDE com impacto, probabilidade e mitigação.

### 2. Mudança de arquitetura

```text
Agora quero adicionar um assistente de IA que lê o PDF do aluno
e responde perguntas sobre o material. Modele apenas as ameaças
dessa mudança e o que precisa mudar no design.
```

O esperado é o agente delimitar o escopo da mudança, atualizar o fluxo de dados e priorizar as ameaças novas — sem refazer o modelo inteiro. Ele deve tratar prompt injection, vazamento entre documentos, custo e retenção no provedor como parte da mudança.

### 3. Revisão do próprio modelo

```text
Leia o modelo que você gerou e aponte as premissas que precisam ser confirmadas
e as ameaças que ainda não têm mitigação. Seja honesto sobre o que ficou em aberto.
```

O esperado é uma lista honesta de lacunas, incluindo o que depende de decisão e o que não foi verificado — não uma nova lista de boas práticas.

## Limites

- A skill não substitui um pentest, uma revisão de código ou um teste de invasão.
- Ela não garante que o sistema é seguro; organiza o que pode dar errado e o que fazer.
- Um modelo é tão bom quanto o contexto recebido. Relatos e hipóteses precisam ser confirmados.
- Testes ativos só em ambiente próprio ou autorizado.
- Em sistemas já em produção, o modelo aponta hipóteses; a validação exige cuidado e janela.

## Como manter

O processo fica em [`SKILL.md`](SKILL.md). Se você quiser adaptar a skill:

1. mantenha o `name` igual ao nome da pasta (`threat-modeling`);
2. ajuste a `description` se o gatilho mudar;
3. preserve a ordem contexto → diagrama → ativos → STRIDE → priorização → mitigação → lacunas;
4. teste com um sistema novo e com uma mudança de arquitetura;
5. atualize este README e a tabela do `AGENTS.md` se o escopo mudar.
