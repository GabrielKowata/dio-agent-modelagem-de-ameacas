# StudyHub — descrição do sistema (fictício)

> **Cenário de laboratório.** O StudyHub não existe. Nenhum dado real deve ser usado neste exercício. O objetivo é dar contexto suficiente para uma modelagem de ameaças, com algumas decisões ainda em aberto, como acontece em um projeto de verdade.

## Contexto

O StudyHub é uma plataforma fictícia de estudos colaborativos. Alunos organizam trilhas, enviam materiais em PDF e comentam o conteúdo uns dos outros. Instrutores publicam trilhas e materiais oficiais. A plataforma tem um plano gratuito e um plano premium pago.

O produto está em MVP, com lançamento previsto para daqui a dois meses. A equipe tem três pessoas desenvolvedoras, uma pessoa de produto e nenhuma pessoa dedicada a segurança.

## Funcionalidades atuais

- Cadastro e login com e-mail e senha.
- Login social com Google.
- Recuperação de senha por e-mail.
- Criação de trilhas de estudo e de materiais em PDF.
- Upload de arquivos de até 50 MB.
- Comentários em trilhas e materiais.
- Painel administrativo para gerenciar usuários, trilhas e denúncias.
- Assinatura do plano premium por cartão, com cobrança recorrente.

## Usuários e permissões

| Ator | O que pode fazer |
|---|---|
| Visitante | ver a página inicial, criar conta e entrar |
| Aluno | criar trilhas próprias, enviar materiais, comentar, assinar o premium |
| Instrutor | publicar trilhas e materiais oficiais, moderar comentários das suas trilhas |
| Administrador | gerenciar qualquer usuário, trilha, material e assinatura; ver denúncias |
| Suporte | consultar dados de conta para atender chamados; não deveria alterar conteúdo |
| Provedor de e-mail | enviar confirmação de conta e recuperação de senha |
| Google | autenticar login social |
| Gateway de pagamento | processar assinatura e cobrança recorrente |

Ainda não existe um processo formal de aprovação para virar instrutor: hoje um administrador marca a conta manualmente.

## Dados

- **Conta:** nome, e-mail, senha (hash), foto de perfil, papel, data de criação.
- **Conteúdo:** trilhas, materiais em PDF, comentários, denúncias.
- **Progresso:** trilhas concluídas, materiais vistos, anotações privadas.
- **Assinatura:** identificador do cliente no gateway, plano, status, histórico de cobrança. A plataforma não armazena o número do cartão.
- **Operação:** logs de acesso, logs de erro, métricas de uso.

Alguns materiais podem conter informações pessoais de terceiros, porque o aluno decide o que envia. A equipe não sabe ainda se precisa moderar conteúdo antes da publicação.

## Arquitetura atual

```text
Navegador (React SPA)
        |
        | HTTPS
        v
Nginx (VM na nuvem)
        |
        +--> API Node.js/Express
                 |
                 +--> PostgreSQL (mesma VM)
                 +--> Redis (cache de sessão e rate limit)
                 +--> Object storage (PDFs)
                 +--> API do gateway de pagamento
                 +--> Provedor de e-mail
                 +--> Google OAuth
```

- A aplicação roda em uma única VM Linux, com Nginx na frente.
- O PostgreSQL e o Redis rodam na mesma VM, acessíveis apenas pela rede local da máquina.
- Os PDFs ficam em um bucket de object storage. Hoje o bucket permite leitura pública, porque o time achou mais simples para exibir o material no navegador.
- A API expõe endpoints REST em `/api`.
- O painel administrativo fica em `/admin`, na mesma aplicação.
- Não há WAF, CDN dedicada nem ambiente de staging separado.
- Os logs vão para o serviço de log do provedor de nuvem.

## Autenticação e autorização

- O login por e-mail e senha devolve um JWT assinado, com validade de sete dias.
- O frontend guarda o JWT no `localStorage`.
- O JWT contém o `id` do usuário e o `papel` (`aluno`, `instrutor` ou `admin`).
- A API confia no `papel` do JWT para liberar rotas administrativas.
- O login social com Google cria ou associa a conta pelo e-mail retornado.
- A recuperação de senha envia um link com token de uso único, válido por uma hora.
- Não há MFA, nem para administradores.
- Sessões não podem ser revogadas antes de expirar, exceto trocando a senha.

## Upload e compartilhamento

- O upload é feito pelo navegador direto para a API, que valida extensão e tamanho e grava no bucket.
- O nome do arquivo é preservado para exibição, mas o objeto recebe um identificador aleatório.
- O download é feito por uma URL do bucket.
- Ainda não existe compartilhamento por link público. A próxima feature planejada é permitir que o aluno gere um link para enviar um material a alguém que não tem conta no StudyHub.
- O time ainda não decidiu se o link público deve expirar, se deve permitir download ou apenas visualização, e se o dono do material pode revogar o link.

## Operação e infraestrutura

- Deploy manual, direto na VM, sem pipeline automatizado.
- Backup diário do PostgreSQL para o mesmo provedor de nuvem.
- Acesso à VM por SSH com chave, compartilhada entre as três pessoas desenvolvedoras.
- As credenciais de produção ficam em um arquivo `.env` na VM.
- Não há teste de restauração de backup.
- O time não definiu política de retenção de dados nem processo de exclusão de conta.
- A equipe quer lançar o MVP em duas semanas e admite cortar controles para cumprir o prazo.

## O que ainda está em aberto

- O StudyHub precisa atender à LGPD? A equipe acredita que sim, mas não confirmou.
- O link público deve ser acessível sem login? Essa é a intenção inicial.
- O bucket pode ficar privado sem quebrar a experiência de leitura?
- Os PDFs precisam de antivírus ou moderação antes de ficarem disponíveis?
- O suporte pode ver dados de qualquer conta ou só os necessários para o chamado?
- Qual é o volume esperado de acessos no lançamento?

## O que este cenário não é

Este documento não é um relatório de segurança nem uma lista de falhas. Ele descreve um sistema fictício para que a modelagem de ameaças possa ser praticada com contexto realista. Testes ativos, se houver, só podem ser feitos em ambiente próprio ou autorizado.
