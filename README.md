# IG Manager: documentação técnica

> **Versão documentada:** branch `main` do repositório `ReverieJacket/ig-manager` (30/11/2026).

---

## 1. Visão geral

O IG Manager é uma aplicação web para **gerenciar vários perfis do Instagram de clientes diferentes**. Com ela, o administrador cria, agenda e publica posts; o cliente dono do perfil aprova ou recusa o que vai ser publicado; e o sistema coleta os comentários e as curtidas depois da publicação.

O sistema **não usa a API oficial da Meta**. Publicar, conectar perfis e ler comentários são feitos por **automação de navegador (Playwright)**, que opera o Instagram Web como uma pessoa faria.

### Perfis de uso

| Perfil | Quem é | O que faz |
|---|---|---|
| **Administrador** | Agência ou gestor (ex.: André) | Cadastra clientes, usuários e perfis do Instagram; conecta perfis; cria, agenda, cancela e retoma postagens; vê comentários e engajamento; gerencia a equipe |
| **Cliente** | Empresa dona do perfil | Vê as próprias postagens; **defere ou indefere** os posts agendados; informa e conecta os próprios perfis; gerencia a própria senha |

### Tecnologias

| Camada | Tecnologia |
|---|---|
| Frontend | Vue 3, Vite, vue-router |
| Backend (API) | Node.js 20+, Express 5 (CommonJS) |
| Banco e arquivos | Supabase (PostgreSQL + Storage + Realtime) |
| Automação | Playwright (Chromium ou Edge) |
| Publicador | Electron (app de bandeja do Windows) |
| Hospedagem | Vercel (site + API) e app Publicador no computador do administrador |
| Logs | pino / pino-http |

---

## 2. Arquitetura

```mermaid
flowchart TB
    U["Cliente / Admin<br/>(navegador ou celular)"]

    subgraph VERCEL["Site na Vercel (24 h)"]
        FE["Frontend Vue<br/>(estático)"]
        API["API Express<br/>(rotas /api, modo api)"]
    end

    subgraph SUPA["Supabase"]
        DB[("Postgres<br/>dados")]
        ST[("Storage<br/>imagens")]
        RT["Realtime<br/>tela remota"]
    end

    subgraph PC["Computador do administrador"]
        PUB["Publicador<br/>(app Electron)"]
        PW["Playwright"]
    end

    IG(["instagram.com"])

    U -->|"HTTPS + cookie"| FE
    FE --> API
    API --> DB
    API --> ST
    PUB -->|"pedidos: a cada 4 s<br/>vencidas: a cada 15 s<br/>sinal de vida: a cada 30 s"| API
    PUB --> PW --> IG
    U -.-> RT
    PUB -.-> RT
```

> Setas contínuas: requisições HTTP. Setas pontilhadas: **tela remota**, a transmissão do Instagram pelo Supabase Realtime quando alguém conecta um perfil pelo site.

A decisão central da arquitetura é a **separação entre o site e o Publicador**:

- O **site** (telas + API) fica no ar 24 horas na Vercel, mas a Vercel não abre navegador.
- O **Publicador** é quem conversa com o Instagram. Ele roda no computador do administrador (que tem tela, sessão do Instagram e IP residencial) e **busca trabalho no banco**: publicações vencidas e pedidos do site.
- Os dois só se comunicam **pelo banco**. O site grava pedidos na tabela `tarefas_automacao`; o Publicador os executa e grava o resultado.

### Modos de execução (`IG_MODO`)

O mesmo código do backend roda de três formas:

| Modo | Onde roda | O que faz |
|---|---|---|
| `completo` (padrão) | Computador de desenvolvimento (`npm run dev:backend`) | API e Publicador no mesmo processo |
| `api` | Vercel (`api/index.js`) | Só a API. Publicar, conectar e coletar viram pedidos ao Publicador |
| `publicador` | App Electron ou `npm run publicador` | Só o Publicador: publica o que venceu e atende os pedidos |

### Espaços (multi-inquilino)

Cada administrador que se cadastra pelo Publicador ganha um **espaço** próprio, com clientes, perfis, postagens e Publicador separados. Tabelas principais têm `espaco_id`. O middleware de autenticação abre um contexto (`AsyncLocalStorage`) com o espaço do usuário, e os repositórios filtram toda consulta por ele. Um administrador pode convidar outros para o mesmo espaço (tela **Equipe**).

---

## 3. Estrutura do repositório

```
ig-manager/
├─ backend/          API, regras de negócio e automação do Instagram
│  ├─ src/           Código da aplicação (detalhado na seção 4)
│  ├─ db/migrations/ Scripts SQL do banco (seção 6)
│  ├─ scripts/       Utilitários de linha de comando
│  └─ storage/       Gerado em execução: uploads, logs, sessões (não versionado)
├─ frontend/         Interface web (seção 5)
├─ api/index.js      Entrada da API na Vercel (mesmo Express, modo "api")
├─ publicador/       App "IG Manager Publicador" (Electron, seção 8)
├─ deploy/
│  └─ vercel/        Passo a passo da implantação: Vercel + Publicador
├─ vercel.json       Build do frontend e roteamento de /api na Vercel
├─ .vercelignore     O que não sobe para a Vercel
├─ .github/workflows
│  ├─ ci.yml         Verifica a sintaxe do backend e o build do frontend
│  └─ publicador.yml Gera o instalador .exe do Publicador (tag publicador-v*)
└─ package.json      npm workspaces (backend e frontend) e atalhos de comandos
```

---

## 4. Backend (`backend/src`)

O backend segue uma **arquitetura em camadas**. Cada camada só conversa com a de baixo:

```mermaid
flowchart LR
    R["routes"] --> V["validators"] --> S["services"] --> REP["repositories"] --> SB[("Supabase")]
    S --> P["publicador/"] --> A["automacao/instagram/"] --> PW["Playwright"]
```

### 4.1 Arquivos de entrada

| Arquivo | Responsabilidade |
|---|---|
| `server.js` | Ponto de entrada local. No modo `completo`, liga o Publicador antes de abrir a porta; registra falhas fora das rotas; desliga o Publicador ao receber Ctrl+C |
| `app.js` | Monta o Express: log de requisições, CORS com credenciais, leitura de JSON, entrega das imagens (`/uploads`, do disco ou por link temporário do Storage), rotas e tratamento de erros |
| `config/env.js` | **Único lugar que lê variáveis de ambiente**. Define modo, caminhos, duração das sessões, intervalos do Publicador, limites de upload e opções de conexão |

### 4.2 `routes/`: camada HTTP

Recebem a requisição, validam a entrada e escolhem o status da resposta. Não acessam o banco diretamente. O `index.js` define quem pode acessar cada grupo:

| Arquivo | Prefixo | Acesso | Responsabilidade |
|---|---|---|---|
| `index.js` | — | — | Agrupa as rotas e aplica autenticação e perfil por grupo |
| `auth.routes.js` | `/auth` | público / logado | Login, logout, usuário atual, troca de nome e senha |
| `convites-publicos.routes.js` | `/contas/convites` | público | Link de convite para o cliente informar o @ |
| `clientes.routes.js` | `/clientes` | admin | CRUD de clientes, usuários e perfis do cliente; geração de link |
| `usuarios.routes.js` | `/usuarios` | admin | Editar, desativar e redefinir a senha de usuários-cliente |
| `perfis.routes.js` | `/perfis` | admin | Perfis do Instagram: status, alertas de sessão expirada, envio de arquivo de sessão, renomear e remover |
| `contas.routes.js` | `/contas` | admin | Conectar e desconectar o Instagram de um perfil |
| `publicacoes.routes.js` | `/publicacoes` | admin | Listar, criar (agora ou agendada), cancelar, retomar, responder a aprovação em nome do cliente, comentários e código do post |
| `tarefas.routes.js` | `/tarefas` | admin | Andamento de um pedido feito ao Publicador |
| `publicador.routes.js` | `/publicador` | admin (token) | API usada pelo app Publicador instalado (vencidas, pedidos, resultados, sinal de vida) |
| `administradores.routes.js` | `/administradores` | admin | Equipe: administradores do mesmo espaço |
| `minha-area.routes.js` | `/minha-area` | cliente | Perfis, postagens e aprovações **do próprio cliente** (o id vem sempre da sessão, nunca da URL) |

A tabela completa de rotas está no `README.md` do repositório.

### 4.3 `validators/`

| Arquivo | Responsabilidade |
|---|---|
| `publicacoes.validator.js` | Converte e valida entradas: ids, nova publicação (imagem, legenda, conta, data), paginação e código/URL do post |

### 4.4 `services/`: regras de negócio

| Arquivo | Responsabilidade |
|---|---|
| `auth.service.js` | Login, leitura da sessão, troca de senha, formato público do usuário. Cada token leva uma "versão de sessão": trocar a senha invalida as sessões antigas |
| `administradores.service.js` | Cadastro de administrador pelo Publicador (cria um espaço novo) e gestão da equipe |
| `clientes.service.js` | Clientes, usuários-cliente (com senha temporária) e perfis vinculados |
| `contas.service.js` | Regras básicas de perfis do Instagram (validação do @, conta ativa) |
| `perfis.service.js` | Perfis vistos pelo administrador: status (`conectado`, `aguardando`, `expirada`), cadastro dentro de um cliente, renomear, remover e lista dos que precisam de atenção |
| `convites-contas.service.js` | Links de convite de uso único (token guardado como hash SHA-256, com validade) |
| `publicacoes.service.js` | Criar, listar e completar publicações com dados de conta e cliente |
| `aprovacoes.service.js` | Fluxo de aprovação: deferir, indeferir (com categoria e motivo), deferir em lote, mudar a resposta até o horário |
| `retomada.service.js` | Retomar posts que ficaram sem resposta (até 30 dias) ou atrasados: publicar agora ou reagendar |
| `agendador.service.js` | Ponte com o Publicador: pede uma rodada imediata quando algo é agendado |
| `automacao.service.js` | Ações que precisam do navegador. No modo `completo` executa na hora; no modo `api` grava um pedido para o Publicador |
| `publicador.service.js` | Executa uma publicação: atualiza status, chama a automação, guarda o código do post |
| `publicador-servidor.service.js` | "Lado do servidor" do Publicador: decide o que fazer com cada vencida (publicar, marcar atrasada ou prazo esgotado), entrega e conclui pedidos |
| `publicador-estado.service.js` | Informa se o Publicador está ligado (pelo sinal de vida) e bloqueia ações que exigem ele online |
| `instagram-auth.service.js` | Conexão de um perfil: abre o navegador, espera o login e salva a sessão |
| `sessao-importada.service.js` | Recebe pelo site um arquivo de sessão gerado com `npm run login:instagram` e o valida (usado com `CONEXAO_NO_SERVIDOR=false`) |
| `comentarios.service.js` | Coleta de comentários, respostas e curtidas; listagem paginada |
| `comentarios.sincronizacao.js` | **Função pura** que compara o coletado com o salvo: nunca apaga, só marca como removido quando a coleta foi completa |

### 4.5 `repositories/`: acesso a dados

Uma tabela por arquivo. Só conhecem o Supabase e aplicam o filtro de espaço.

| Arquivo | Tabela |
|---|---|
| `publicacoes.repository.js` | `publicacoes` (define os status e estados de aprovação) |
| `clientes.repository.js` | `clientes` |
| `contas.repository.js` | `contas_instagram` e `convites_contas_instagram` |
| `usuarios.repository.js` | `usuarios` |
| `espacos.repository.js` | `espacos` |
| `comentarios.repository.js` | `comentarios_instagram` (detecta se a migração 003 já foi aplicada) |
| `curtidas.repository.js` | `curtidas_historico` |
| `tarefas.repository.js` | `tarefas_automacao` (pedidos do site ao Publicador; "pegar" é atômico) |
| `publicador.repository.js` | `publicadores` (sinal de vida por espaço) |

### 4.6 `publicador/`: o trabalhador

| Arquivo | Responsabilidade |
|---|---|
| `ciclo.js` | Laço principal: a cada **15 s** publica as vencidas; a cada **4 s** atende pedidos; a cada **30 s** envia o sinal de vida. Detecta quando o computador dormiu e marca o que venceu como atrasado |
| `porta-local.js` | Acesso aos dados direto no banco (modo `completo` ou `npm run publicador`) |
| `porta-remota.js` | Acesso aos dados pelas rotas `/api/publicador/*` com o token do administrador (app instalado, que não tem a chave do banco) |
| `automacao.js` | Só a parte do navegador, sem banco: publicar e coletar, um de cada vez. Separado para o app instalado poder usá-lo |

### 4.7 `automacao/instagram/`: Playwright

| Arquivo | Responsabilidade |
|---|---|
| `navegador.js` | Abre o navegador com a sessão da conta e confirma o login |
| `sessao.js` | Caminho do arquivo de sessão por conta (`conta-<id>.json`), restauração e verificação |
| `publicar.js` | Orquestra a publicação: Criar → imagem → editor → legenda → Compartilhar → confirmação |
| `passos.js` | Cada etapa da publicação isolada; confirma o sucesso pela resposta da API interna do Instagram, pela mensagem na tela ou pelo erro |
| `coletar.js` | Abre o post, carrega todos os comentários e expande as respostas (com limites de segurança) |
| `comentarios.js` | Extrai comentários, respostas e curtidas usando só atributos estáveis (links, `role`, `<time>`) |
| `curtidas.js` | Lê o contador de curtidas do post (duas estratégias: texto e número ao lado do ícone) |
| `seletores.js` | **Todos os textos e seletores da interface do Instagram (pt-BR)**: é o arquivo a ajustar quando o Instagram muda |
| `tela-remota.js` | Lado do Publicador da tela remota: transmite a página do Instagram (navegador escondido, ~5 imagens por segundo) e repete os toques e o texto de quem está conectando pelo site. Fecha qualquer página fora do Instagram/Facebook |
| `helpers.js` | Utilitários: clicar em elemento visível, salvar captura de tela em falhas |

### 4.8 `middlewares/`

| Arquivo | Responsabilidade |
|---|---|
| `autenticacao.js` | `autenticar` (cookie ou token Bearer, abre o contexto do espaço), `exigirSenhaDefinitiva`, `exigirPerfil` |
| `limiteLogin.js` | Bloqueia por 15 min após 5 senhas erradas (por IP + e-mail) |
| `requisicoes.js` | Log de cada requisição HTTP com id (`x-request-id`) |
| `upload.js` | Recebe a imagem (JPG, PNG ou WEBP) com nome aleatório |
| `erros.js` | Rota não encontrada (404) e conversão de qualquer erro em `{ sucesso: false, mensagem }`, sem vazar detalhes internos |

### 4.9 `lib/`: utilitários

| Arquivo | Responsabilidade |
|---|---|
| `supabase.js` | Cliente Supabase único com a chave de serviço (só no backend) |
| `logger.js` | Logger pino com escopo por módulo e remoção de dados sensíveis |
| `erros.js` | Classe `ErroHttp` (status + mensagem segura) e formatação de erros |
| `fila.js` | Fila que executa uma automação por vez (um navegador por vez) |
| `tokens.js` | Tokens de sessão no formato JWT (HMAC-SHA256), sem dependência externa |
| `senhas.js` | Hash scrypt, validação e geração de senha temporária |
| `cookies.js` | Leitura e escrita do cookie `igm_sessao` (httpOnly, sameSite) |
| `espaco.js` | Contexto do espaço atual e helpers de filtro para os repositórios |
| `tela-remota.js` | Gera o nome secreto do canal Realtime de cada pedido de conexão (lado do site) |
| `canal-realtime.js` | Cliente mínimo do Supabase Realtime via WebSocket nativo, sem dependências (o frontend tem uma cópia em `lib/canalRealtime.js`; as duas devem ficar iguais) |
| `imagens.js` | Onde fica cada imagem: no disco (`storage/uploads`) ou no Supabase Storage. O site grava no Storage; o Publicador baixa para o disco quando precisa |

### 4.10 `backend/scripts/`

| Script | Comando | Para quê |
|---|---|---|
| `login-instagram.js` | `npm run login:instagram -- --conta <id>` | Login manual em um perfil; salva a sessão |
| `verificar-conexao.js` | `npm run verificar:conexao` | Testa a conexão com o Supabase |
| `criar-admin.js` | `npm run criar:admin` | Cria o primeiro administrador |
| `publicador.js` | `npm run publicador` | Publicador sem janela, no terminal |

---

## 5. Frontend (`frontend/src`)

Aplicação Vue 3 de página única. A proteção real fica no backend; o roteador só organiza a navegação.

| Pasta / arquivo | Responsabilidade |
|---|---|
| `main.js` | Cria o app, registra o roteador e define o que fazer quando a sessão expira (volta ao login e depois à tela anterior) |
| `router/index.js` | Rotas e regras de acesso: públicas (login, convite), primeiro acesso obrigatório e telas por perfil |
| `api/` | Uma função por chamada ao backend. `cliente.js` é a base: envia o cookie, converte erros em `Error` e detecta sessão expirada. Demais: `auth`, `clientes`, `perfis`, `contas` (conectar/desconectar), `publicacoes`, `comentarios`, `administradores`, `minhaArea` |
| `composables/` | Estado e lógica reutilizáveis: `useSessao` (usuário logado), `usePublicacoes` (lista, filtros, contadores), `useFormularioPublicacao` (tela Criar), `useComentarios`, `usePublicador` (aviso de Publicador desligado), `useAlertasPerfis`, `useAprovacoesPendentes`, `useAtualizacaoAutomatica` |
| `components/comum/` | `ModalBase.vue` (janela modal reutilizável) e `MenuAcoes.vue` (botão "⋯" com menu de ações) |
| `components/layout/AppLayout.vue` | Menu lateral (gaveta no celular), contadores do menu e aviso de Publicador desligado |
| `components/publicacoes/` | Tabela de publicações (vira cartões no celular), resumo por status, upload de imagem, campos de agendamento, `SeletorPerfis` (perfis agrupados por cliente), `ModalIndeferir`, `ModalRetomar`, modal e item de comentário |
| `components/perfis/` | `TelaRemota.vue` (login do Instagram pelo site) e `ModalEnviarSessao.vue` (envio do arquivo de sessão) |
| `lib/canalRealtime.js` | Cliente do Supabase Realtime usado pela tela remota |
| `constants/`, `utils/` | Status, rótulos e limites; formatação de data, status e curtidas; `utils/imagem.js` reduz imagens grandes antes do envio (limite de ~4 MB da Vercel) |
| `styles/base.css` | Variáveis de cor e classes globais |

### Telas

| Tela | Perfil | Função |
|---|---|---|
| Login | todos | E-mail e senha, opção "manter conectado por 30 dias" |
| Primeiro acesso | todos | Obriga quem entrou com senha temporária a criar a própria |
| Cadastro por convite | público | O cliente informa o @ do perfil pelo link recebido |
| **Postagens** | admin | Lista com filtros por status e cliente, aprovação, engajamento e ações (cancelar, retomar, comentários) |
| **Criar** | admin | Nova publicação: imagem, legenda, um ou vários perfis (agrupados por cliente), publicar agora ou agendar. Perfis sem sessão só podem ser escolhidos para agendamento |
| **Clientes** | admin | Clientes com abas *Perfis do Instagram* (conectar, link, enviar sessão) e *Usuários* |
| **Equipe** | admin | Administradores do mesmo espaço |
| **Minhas postagens** | cliente | Publicadas e programadas dos próprios perfis, mais as que ficaram sem resposta (podem ser retomadas) |
| **Aprovações** | cliente | Abas *Pendentes* (deferir, indeferir, deferir várias), *Sem resposta* (retomar) e *Respondidas* (mudar a resposta até o horário) |
| **Meus perfis** | cliente | Informar o @ e conectar o próprio Instagram |
| **Meu perfil** | todos | Nome e troca de senha |

---

## 6. Banco de dados (Supabase)

As tabelas são criadas pelas migrações em `backend/db/migrations/`, executadas manualmente no SQL Editor do Supabase, **em ordem**. Todas podem ser executadas mais de uma vez. O RLS está ligado e sem políticas: só o backend (chave de serviço) acessa.

### Tabelas principais

```mermaid
erDiagram
    espacos ||--o{ usuarios : "tem"
    espacos ||--o{ clientes : "tem"
    espacos ||--o{ convites_contas_instagram : "tem"
    espacos ||--o{ tarefas_automacao : "tem"
    espacos ||--o| publicadores : "sinal de vida"
    clientes |o--o{ usuarios : "acesso do cliente"
    clientes ||--o{ contas_instagram : "possui"
    clientes ||--o{ convites_contas_instagram : "recebe"
    contas_instagram ||--o{ publicacoes : "publica"
    publicacoes ||--o{ comentarios_instagram : "recebe"
    publicacoes ||--o{ curtidas_historico : "registra"
    comentarios_instagram |o--o{ comentarios_instagram : "respostas"
```

**Como ler as pontas das linhas** (notação *crow's foot*, ou "pé de galinha"): o símbolo de dentro é o mínimo e o de fora é o máximo.

| Símbolo | Significa |
|---|---|
| círculo | zero (ligação opcional) |
| traço | um |
| pé de galinha (*crow's foot*) | muitos |

Exemplo: entre `contas_instagram` e `publicacoes`, o lado do perfil tem dois traços (**exatamente um**) e o lado da publicação tem círculo + pé de galinha (**zero ou muitas**). Ou seja, cada publicação pertence a um perfil, e um perfil pode ter nenhuma ou várias publicações.

> Usuários do perfil **admin** não têm cliente; usuários do perfil **cliente** sempre têm. As respostas a comentários apontam para o comentário pai pelo id do Instagram (`ig_comentario_pai_id`).

| Tabela | Conteúdo |
|---|---|
| `espacos` | Área isolada de cada administrador cadastrado |
| `usuarios` | Login (e-mail, hash da senha, perfil, senha temporária, versão da sessão) |
| `clientes` | Empresas atendidas |
| `contas_instagram` | Perfis do Instagram (@, cliente, quando a sessão foi salva, se a sessão expirou) |
| `convites_contas_instagram` | Links de uso único para o cliente informar o @ |
| `publicacoes` | Post: imagem, legenda, horário, status, aprovação, código do post, curtidas |
| `comentarios_instagram` | Comentários e respostas coletados (nunca apagados, só marcados) |
| `curtidas_historico` | Uma linha por coleta de curtidas |
| `tarefas_automacao` | Pedidos do site ao Publicador (conectar, desconectar, coletar) |
| `publicadores` | Último sinal de vida do Publicador de cada espaço |

### Migrações

| Arquivo | O que faz |
|---|---|
| `001_comentarios.sql` | Tabela de comentários e código do post |
| `002_curtidas.sql` | Curtidas na publicação e histórico |
| `002_convites_contas_instagram.sql` | Convites de cadastro de perfil (*numeração duplicada com a anterior*) |
| `003_respostas_e_curtidas_de_comentarios.sql` | Respostas a comentários e curtidas de cada comentário |
| `004_clientes_usuarios.sql` | Tabelas `clientes` e `usuarios`; vínculo das contas com o cliente |
| `005_area_cliente.sql` | Senha temporária, versão da sessão, autoria das contas |
| `006_excluir_cliente.sql` | Exclusão definitiva de um cliente (contas, usuários e convites) numa única transação; bloqueada se houver publicações |
| `007_sessao_expirada.sql` | Marca o perfil cuja sessão do Instagram parou de funcionar (`sessao_expirada_em`, `sessao_erro`) |
| `008_aprovacoes.sql` | Colunas de aprovação e status `recusada` |
| `009_cancelar_publicacao.sql` | Status `cancelada` e autoria do cancelamento |
| `010_retomar_publicacao.sql` | Retomada de posts sem resposta |
| `011_publicador.sql` | Status `atrasada`, `tarefas_automacao`, sinal de vida, bucket de imagens |
| `012_espacos.sql` | Espaços e `espaco_id` em todas as tabelas principais |

---

## 7. Fluxos principais

### 7.1 Ciclo de vida de uma publicação

```mermaid
stateDiagram-v2
    [*] --> agendada : agendar
    [*] --> publicando : publicar agora

    agendada --> publicando : deferida
    agendada --> recusada : indeferida<br/>ou sem resposta
    agendada --> atrasada : Publicador<br/>desligado
    agendada --> cancelada : cancelar

    recusada --> agendada : deferir<br/>ou retomar
    atrasada --> agendada : retomar
    recusada --> cancelada : cancelar
    atrasada --> cancelada : cancelar

    publicando --> publicada : sucesso
    publicando --> erro : falha

    publicada --> [*]
    erro --> [*]
    cancelada --> [*]
```

> Círculo preto: **estado inicial** (a publicação é criada). Círculo com anel: **estado final** (publicada, erro ou cancelada; não muda mais). É a notação padrão de diagramas de estado da UML.

- **Publicar agora** não passa por aprovação e exige o Publicador ligado.
- **Agendada** nasce com aprovação pendente. Só é publicada se for **deferida**.
- O cliente pode mudar a resposta até o horário. O administrador pode responder em nome dele (fica registrado).
- **Recusada**: indeferida pelo cliente ou sem resposta até o horário ("prazo esgotado"). Se o cliente mudar para deferida antes do horário, ela volta a ser agendada.
- **Recusada por prazo esgotado** pode ser retomada em até 30 dias (publicar agora ou reagendar).
- **Atrasada**: o Publicador estava desligado no horário. Não sai sozinha: o administrador escolhe publicar agora ou reagendar.
- **Cancelar**: só o administrador, para publicações agendadas, recusadas ou atrasadas. Nada é apagado; a publicação fica no histórico como cancelada.

### 7.2 Como uma publicação sai

1. O Publicador consulta as agendadas vencidas a cada 15 s.
2. Para cada uma, o servidor **relê** o registro e decide: publicar, marcar como atrasada ou como prazo esgotado. Ao publicar, ele **reserva** o registro (`agendada → publicando`) para que dois Publicadores nunca publiquem o mesmo post.
3. O Publicador baixa a imagem, abre o navegador com a sessão da conta e executa os passos no Instagram.
4. O sucesso é confirmado pelo primeiro sinal conclusivo: resposta da API interna do Instagram (`status: ok`), mensagem de sucesso na tela ou mensagem de erro.
5. O resultado e o código do post (`instagram.com/p/<código>/`) são gravados.

### 7.3 Conexão de um perfil do Instagram

O sistema **nunca recebe a senha do Instagram**. A pessoa faz o login num navegador e o sistema guarda só a sessão (cookies) em `storage/instagram-sessoes/conta-<id>.json`. Há três formas:

| Forma | Quando | Como |
|---|---|---|
| Navegador local | Desenvolvimento (modo `completo`) | O Chromium abre na própria máquina |
| **Tela remota** | Site na Vercel com `SUPABASE_ANON_KEY` | O Publicador abre o Instagram num navegador escondido e transmite a tela por um canal secreto do Supabase Realtime; quem clicou em "Conectar" vê a tela e faz o login pelo próprio site, de qualquer aparelho. Os toques e o texto voltam pelo mesmo canal |
| Envio de arquivo | Backend com `CONEXAO_NO_SERVIDOR=false` | Login com `npm run login:instagram` no computador e envio do arquivo em Clientes → ⋯ → Enviar sessão |

### 7.4 Coleta de comentários e curtidas

1. O administrador clica em "Atualizar agora" no modal de comentários (no modo `api`, isso vira um pedido ao Publicador).
2. A automação abre o post, rola e clica em "carregar mais" até a lista parar de crescer, e expande todas as respostas.
3. Na mesma visita, lê o contador de curtidas.
4. A sincronização grava os novos, atualiza os existentes e **só marca como removido** o que sumiu quando a coleta foi completa e não veio vazia. Nada é apagado.
5. Curtidas abreviadas ("1,2 mil") ficam marcadas como aproximadas; contador oculto mantém o valor anterior.

### 7.5 Autenticação

- Login por e-mail e senha; a senha é guardada com **scrypt**.
- A sessão é um token assinado em **cookie httpOnly**: 8 horas, ou 30 dias com "manter conectado".
- Usuários criados pelo administrador recebem uma **senha temporária** (mostrada uma única vez) e são obrigados a trocá-la no primeiro acesso.
- Trocar a senha ou o e-mail, redefinir a senha ou desativar o usuário **encerra todas as sessões** dele.
- O app Publicador entra com um administrador e recebe um token longo (180 dias), guardado criptografado pelo Windows.

---

## 8. App Publicador (`publicador/`)

Aplicativo Electron que fica no ícone ao lado do relógio do Windows.

| Arquivo | Responsabilidade |
|---|---|
| `main.js` | Processo principal: bandeja, janelas, login salvo (criptografado), notificações, aviso ao fechar, retomada após o sono, início com o Windows |
| `janela.html` | Interface da janela do app (login, próximas publicações, atrasadas, confirmação de saída) |
| `preload.js` | Ponte segura entre a janela e o processo principal: a janela só enxerga as funções expostas, nunca o Node.js |
| `package.json` | Dependências (Electron, electron-builder) e configuração do instalador NSIS |
| `scripts/copiar-backend.js` | Antes de gerar o instalador, copia `backend/src` para dentro do app (sem o `.env`) |
| `icone*.png`, `icone.ico` | Ícones de ligado/desligado e do instalador |

Comportamento principal:

- Usa o **mesmo código** do backend (`publicador/ciclo.js`), mas acessa os dados **só pelo site**, com o login do administrador. O app não tem a chave do banco.
- Ao abrir, transforma o que venceu enquanto estava desligado em *atrasada* e pergunta se publica agora ou reagenda.
- Ao fechar ou desligar o Windows, avisa quantas publicações agendadas não vão sair.
- É instalado por um `.exe` publicado em **Releases** do GitHub (ver seção 10.1).
- **Use um Publicador por vez.**

---

## 9. Configuração (`backend/.env`)

| Variável | Para quê |
|---|---|
| `PORT` | Porta da API local (padrão 3000) |
| `FRONTEND_URL`, `CORS_ORIGIN` | Endereço do site (links de convite e CORS) |
| `AUTH_SEGREDO` | Segredo que assina as sessões (obrigatório, mínimo 32 caracteres) |
| `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` | Acesso ao banco (chave secreta, só no backend) |
| `SUPABASE_ANON_KEY` | Chave pública: liga a tela remota de conexão |
| `IG_MODO` | `completo`, `api` ou `publicador` |
| `IMAGENS_NO_SUPABASE` | Guarda as imagens no Storage em vez do disco (sempre ligado na Vercel) |
| `CONEXAO_PELO_CLIENTE` | Permite que o cliente conecte o próprio perfil |
| `CONEXAO_NO_SERVIDOR` | `false` impede o backend de abrir o navegador para conectar; a conexão passa a ser por envio do arquivo de sessão |
| `LOG_LEVEL`, `LOG_EM_ARQUIVO` | Nível dos logs e gravação em `storage/logs/backend.log` |

No frontend, `VITE_API_URL` define o endereço da API (em produção, `/api` no mesmo domínio).

---

## 10. Como rodar

### 10.1 Instalar o Publicador (administrador, Windows)

1. No GitHub do projeto, abra **Releases** e baixe o `IG-Manager-Publicador-Setup-x.y.z.exe` da versão mais recente.
2. Execute o instalador. Se aparecer "O Windows protegeu o computador", clique em **Mais informações → Executar assim mesmo** (o instalador não tem assinatura digital).
3. Na janela de entrada:
   - **Já tem conta:** use o e-mail e a senha de administrador do site.
   - **Primeira vez:** clique em **Criar conta de administrador**. Isso cria um espaço novo e vazio.
4. O ícone aparece ao lado do relógio e o site passa a mostrar o Publicador como ligado.

| Detalhe | Como funciona |
|---|---|
| Login | Guarda só um acesso de 180 dias, criptografado pelo Windows. Trocar a senha no site exige entrar de novo |
| Quem pode usar | Só administradores com senha definitiva (quem tem senha provisória troca no site primeiro) |
| Navegador | Usa o Microsoft Edge do Windows; não precisa baixar o Chromium |
| Dados | Sessões do Instagram e registros em `%APPDATA%\IG Manager Publicador\dados` |
| Início | Abre junto com o Windows (dá para desligar no menu do ícone) |
| Atualizar | Baixar o instalador novo e executar por cima; login e perfis são mantidos |
| Quantidade | Um Publicador por espaço |

### 10.2 Desenvolvimento local

Antes, execute todas as migrações no SQL Editor do Supabase, em ordem.

```bash
npm install
npx playwright install chromium

cp backend/.env.example backend/.env      # preencher, inclusive AUTH_SEGREDO
cp frontend/.env.example frontend/.env

npm run verificar:conexao                 # testa o Supabase
npm run criar:admin                       # primeiro administrador
npm run login:instagram -- --conta <id>   # sessão de um perfil

npm run dev:backend                       # http://localhost:3000 (modo completo: API + Publicador)
npm run dev:frontend                      # http://localhost:5173
```

> **Um Publicador por vez.** O `dev:backend` em modo `completo` já roda um Publicador. Se o app Publicador estiver aberto no mesmo espaço, use `IG_MODO=api` no `backend/.env`.

### 10.3 Publicador pelo código

```bash
cd publicador
npm install
npm start            # abre o app Electron (pede o mesmo login)
```

Sem janela, no terminal: `npm run publicador` na raiz do projeto.

### 10.4 Gerar uma versão nova do instalador

1. Aumente `version` em `publicador/package.json` e faça o commit.
2. Crie e envie a tag: `git tag publicador-vX.Y.Z` e `git push origin publicador-vX.Y.Z`.
3. O workflow `.github/workflows/publicador.yml` gera o `.exe` no Windows e o publica em **Releases**.

Também dá para rodar o workflow manualmente (aba **Actions → Run workflow**); nesse caso o `.exe` fica nos *Artifacts* da execução. Para gerar no próprio computador: `cd publicador`, `npm install`, `npm run instalador` (o arquivo sai em `publicador/dist`).

---

## 11. Implantação

O site e a API ficam na **Vercel** (plano gratuito), no ar 24 horas, com o banco, as imagens e o Realtime no **Supabase**. Publicar, conectar perfis e coletar comentários dependem do computador do administrador ligado, com o app **Publicador** aberto. O passo a passo está em `deploy/vercel/README.md`.

Com o Publicador desligado continuam funcionando: login, convites, cadastro, consulta de postagens, aprovações e criação/agendamento de posts.

---

## 12. Limitações

- **Termos de uso:** automatizar o Instagram Web pode violar os termos e levar a bloqueios.
- **Fragilidade da interface:** quando o Instagram muda a tela, a automação pode quebrar; o ajuste se concentra em `automacao/instagram/seletores.js`. Algumas suposições (link de resposta `/r/`, botão "Ver respostas") ainda não foram validadas no Instagram real.
- **Dependência do Publicador:** sem o computador do administrador ligado, nada é publicado (os posts ficam *atrasados*).
- **Vercel Hobby** é para uso não comercial; com clientes pagantes, o adequado é o plano Pro. Envios limitados a cerca de 4 MB (as imagens são reduzidas no navegador).
