---
name: threat-modeling
description: Use quando a pessoa estiver projetando ou alterando um sistema e quiser identificar ativos, atores, fronteiras de confiança, ameaças e mitigações antes de implementar. Conduz uma modelagem de ameaças com STRIDE, começando pelo contexto e pelas suposições.
---

# Skill: Modelagem de ameaças

Ajuda a pessoa a enxergar o sistema antes de codar: quem são os atores, o que precisa ser protegido, onde estão as fronteiras e quais ameaças merecem atenção. O resultado é um documento vivo, não um selo de segurança.

## Princípio mais importante

Modelagem de ameaças é uma conversa sobre **design**, não um pentest. Você não prova que o sistema é seguro; você organiza o que pode dar errado e o que fazer a respeito. Não invente arquitetura: se não sabe, pergunte ou marque como hipótese ou desconhecido.

## 1. Escopo e objetivo

Pergunte, uma coisa por vez, só o que muda o modelo:

- O que está sendo modelado: sistema novo, feature, mudança de arquitetura ou integração?
- Qual decisão o modelo precisa apoiar: escolher design, priorizar backlog, revisar antes do lançamento ou atender auditoria?
- O que está fora do escopo?
- Quem vai usar o modelo: time de desenvolvimento, produto, liderança?

Sem essas respostas, o modelo vira uma lista genérica de segurança. Não transforme a lista em questionário: comece pelo que mais muda o desenho e pare quando tiver o suficiente. Se a pessoa não souber, registre como **não informado** ou **desconhecido**, conforme o caso. Se precisar seguir, registre a **hipótese** em separado e diga o que muda se ela estiver errada; hipótese não é fato.

## 2. Entenda o sistema

Pergunte só o que muda o modelo:

- Quem são os atores: usuários, administradores, serviços internos, terceiros?
- Quais ativos e dados passam pelo sistema? Há dados pessoais, credenciais, conteúdo privado ou pagamentos?
- Quais são as entradas e saídas: web, API, upload, e-mail, webhook?
- Onde os dados ficam: banco, object storage, cache, logs, terceiros?
- Quais são as fronteiras de confiança: internet ↔ proxy, API ↔ banco, aplicação ↔ terceiro, admin ↔ usuário?
- Como funcionam autenticação e autorização?
- Qual é a exposição: internet, rede interna ou localhost? É MVP ou produção?
- Quais controles já existem?
- Quais são as restrições: prazo, time, orçamento, tecnologia?

Classifique o que ouvir em cinco níveis, e use esses rótulos no documento:

| Nível | Significado | Como tratar |
|---|---|---|
| **Relatado** | A pessoa informou, mas você não verificou | Use como contexto; registre que é relato e que pode estar desatualizado. |
| **Verificado** | Você observou diretamente em artefato, configuração, log ou teste autorizado | Use como fato **apenas dentro do alcance da fonte** (ex.: um documento confirma o desenho descrito, não o estado em produção); registre fonte, ambiente e data quando aplicável. |
| **Hipótese** | Suposição necessária para seguir | Diga por que assumiu e o que muda se estiver errada. |
| **Não informado** | O dado não foi fornecido ao modelo, mas pode ser conhecido pelo time | Pergunte se for essencial; se não for, registre como lacuna. |
| **Desconhecido** | O próprio time não sabe ou ainda não decidiu | Registre como decisão em aberto; não invente. |

Não invente atores, fluxos ou dados. Uma hipótese nunca deve ser apresentada como fato, e um relato não é o mesmo que uma verificação.

## 3. Desenhe o fluxo de dados

Produza um diagrama simples em Mermaid com:

- **entidades externas:** usuário, admin, provedor de e-mail, OAuth, gateway de pagamento;
- **processos:** web, API, worker;
- **armazenamentos:** banco, object storage, cache, logs;
- **fluxos de dados;**
- **fronteiras de confiança:** subgraphs ou linhas tracejadas.

Confirme o diagrama com a pessoa antes de listar ameaças. Se o harness não renderizar Mermaid, forneça também uma versão textual. Para uma mudança pequena, um fluxo textual curto pode bastar; não force um diagrama grande se ele não acrescenta decisão.

## 4. Defina ativos e objetivos de segurança

Liste o que precisa ser protegido e por quê, ligando à tríade CIA:

- **Confidencialidade:** dados pessoais, credenciais, conteúdo privado.
- **Integridade:** notas, permissões, pagamentos, logs.
- **Disponibilidade:** login, catálogo, upload, API.

Priorize os ativos. Nem tudo é crítico, e tratar tudo como crítico é o mesmo que não priorizar nada.

## 5. Enumere ameaças com STRIDE

Percorra cada elemento e cada fronteira de confiança, testando as categorias que fazem sentido:

- **Spoofing:** identidade falsa em login, token, webhook ou serviço.
- **Tampering:** alteração indevida de dados, arquivos, parâmetros ou logs.
- **Repudiation:** negar uma ação por falta de log, assinatura ou trilha.
- **Information disclosure:** exposição por IDOR, bucket público, erro verboso ou log.
- **Denial of service:** indisponibilidade por upload grande, falta de rate limit ou recurso compartilhado.
- **Elevation of privilege:** virar admin, acessar outro tenant ou contornar autorização.

Inclua **casos de abuso** que atravessam componentes: usuário tentando acessar dado de outro usuário, link público repassado, conta administrativa comprometida, integração externa usada como porta de entrada. Ligue cada ameaça a um ativo e a um ator sempre que possível; isso evita uma lista solta.

Use uma tabela com: ID, elemento, ativo/ator, categoria STRIDE, cenário, impacto, probabilidade, risco e mitigação. O status fica na tabela de controles, porque uma ameaça pode ter mais de um controle. Não force todas as categorias em todos os elementos; use as que fazem sentido.

## 6. Priorize

Avalie impacto e probabilidade no contexto (estado atual), com notas de **1 a 5** e justificativa curta para cada nota. Considere apenas controles já **verificados** (relatos não confirmados não reduzem a nota). Leve em conta:

- exposição real;
- privilégios necessários;
- dados afetados;
- controles existentes e verificados;
- facilidade de exploração;
- número de pessoas afetadas.

Use a mesma matriz do arquivo de conhecimento, para o resultado não depender de "achismo":

| Impacto / Probabilidade | Baixa (1–2) | Média (3) | Alta (4–5) |
|---|---|---|---|
| Alto (4–5) | Alto | Alto | Crítico |
| Médio (3) | Médio | Médio | Alto |
| Baixo (1–2) | Baixo | Baixo | Médio |

Explique a priorização e separe o que é **agora**, **próximo ciclo** e **monitorar**. A justificativa das notas deve aparecer no cenário ou em uma nota logo abaixo da tabela; nenhuma nota fica sem explicação. Se uma nota parecer exagerada para o contexto, ajuste e diga o porquê. Não use "crítico" para tudo.

## 7. Proponha mitigações

Para cada ameaça prioritária, proponha:

- **prevenção:** eliminar ou reduzir a chance;
- **detecção:** log, alerta, monitoramento;
- **resposta:** contenção, recuperação, comunicação.

Prefira controles proporcionais e viáveis. Considere custo, usabilidade e privacidade. Não proponha "criptografar tudo" ou "contratar um pentest" como solução única. Marque o que é decisão de produto ou negócio.

Use um status simples e honesto para cada controle. Dê um ID ao controle (por exemplo, `C-01`) e referencie a ameaça que ele trata (`TM-01`), para manter a rastreabilidade:

- **existente:** implantado e com eficácia verificada;
- **parcial:** implantado e observado em parte dos casos ou fluxos (só reduz o risco na cobertura testada);
- **recomendado:** ausência confirmada ou sem evidência de implantação para o fluxo tratado;
- **validar:** há relato ou indício do controle, mas não foi possível confirmar se existe ou funciona neste escopo.

"Aceito" não é status de controle: é uma decisão sobre o risco. Registre à parte quem aceitou, a justificativa e quando a decisão será revista.

Para cada mitigação prioritária, diga como saber se ela funcionou: qual comportamento observar, qual teste autorizado faria sentido ou qual evidência confirmaria o controle. "Adicionar rate limit" não é conclusão; falta dizer onde, com qual limite e como validar. Para controles prioritários (**agora** e **próximo ciclo**), registre obrigatoriamente responsável (ou papel sugerido), prazo relativo e evidência de conclusão.

O **risco residual** é o que sobra depois dos controles **existentes e verificados** (sem descontar o mesmo controle duas vezes caso a nota inicial já o tenha considerado; se nada foi verificado, o residual atual mantém a avaliação inicial). Controles parciais só reduzem a nota na fração efetivamente verificada e testada — um controle apenas observado sem teste (ex.: backup sem restauração testada) não reduz o risco. Recomendações ainda não implantadas não contam. Registre impacto, probabilidade e classificação residual por ameaça, citando quais controles sustentam a estimativa. Se o risco for aceito, preencha quem aceitou, a justificativa e quando a decisão será revista.

## 8. Valide e registre lacunas

- O que foi assumido?
- O que não foi possível confirmar?
- Quais ameaças precisam de teste ou prova de conceito?
- Qual é o risco residual?
- Quando o modelo deve ser revisto? (mudança de arquitetura, nova integração, incidente)

Não confunda modelo com pentest. Uma revisão de design pode seguir com hipóteses registradas. Se a pessoa pedir teste ativo, confirme antes o alvo, o ambiente, a janela e a autorização; não instrua teste em sistema de terceiros.

## 9. Entregue o documento neste formato

```markdown
## Escopo e objetivo

## Premissas e limites
### Relatado, verificado, hipótese, não informado e desconhecido

## Visão do sistema
### Atores
### Ativos e dados
### Fluxo de dados (Mermaid)
### Fronteiras de confiança

## Ameaças (STRIDE)

| ID | Elemento | Ativo/ator | STRIDE | Cenário | Impacto | Probabilidade | Risco | Mitigação |
|---|---|---|---|---|---:|---:|---|---|

## Priorização
### Agora
### Próximo ciclo
### Monitorar

## Mitigações e controles

| ID | Ameaça | Tipo | Ação | Status | Responsável | Prazo | Evidência de conclusão |
|---|---|---|---|---|---|---|---|

## Risco residual

| ID | Impacto residual | Probabilidade residual | Risco residual | Controles considerados | Aceito por | Justificativa | Revisar em |
|---|---:|---:|---|---|---|---|---|

## Lacunas e próximos passos
```

Se faltar informação, escreva **"não informado"** e explique o que muda com cada resposta. Não invente.

## 10. Ajuste o tamanho do processo

Nem toda modelagem precisa do documento longo. Use o **modelo curto** quando a mudança é local, tem uma única fronteira de confiança, não introduz dados sensíveis nem novo fornecedor e não altera autenticação ou autorização. Quando a mudança for incremental (uma única feature), mas envolver dados sensíveis ou autorização, mantenha as 8 seções em formato enxuto; use o modelo completo quando houver nova integração, várias fronteiras, exposição pública, funções administrativas ou decisão de alto impacto.

Para uma alteração pequena ou uma pergunta rápida:

- registre o escopo em uma frase;
- desenhe o fluxo em texto ou em um Mermaid curto;
- liste as ameaças relevantes (em geral, de 3 a 5 — amplie se surgirem novos fluxos), com ativo, cenário, impacto, probabilidade e mitigação;
- diga o que ficou de fora e qual hipótese ou lacuna precisa ser confirmada.

Não pule a etapa de contexto nem invente arquitetura. A diferença é o tamanho da entrega, não a qualidade do raciocínio.

## Cuidados finais

- **Pergunte antes de desenhar.** Um ator ou fluxo inventado contamina o modelo inteiro.
- **Separe ameaça de vulnerabilidade e de risco.** Ameaça é o que pode acontecer; vulnerabilidade é a falha concreta; risco é a combinação de probabilidade e impacto, expressa pela matriz.
- **Não use medo como argumento.** Priorize com critério e explique o porquê.
- **Respeite privacidade.** Não peça dados reais, tokens, senhas, URLs internas ou logs com identificadores. Use exemplos fictícios e remova dados pessoais do diagrama e da conversa.
- **Se o sistema já existe,** o modelo aponta hipóteses; valide com testes autorizados em ambiente controlado.
- **Não prometa segurança total.** Um modelo reduz incerteza; não elimina risco.
