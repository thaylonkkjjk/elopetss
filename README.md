### Mundo ONG 🐾

Plataforma web desenvolvida para aproximar ONGs de proteção animal da comunidade. O sistema permite divulgar animais disponíveis para adoção, publicar pedidos de ajuda e apresentar informações e meios de contato das organizações.

O Mundo ONG também possui áreas específicas para ONGs e administradores. As organizações aprovadas podem gerenciar seus perfis e publicações, enquanto a administração analisa cadastros, acompanha denúncias e realiza a moderação da plataforma.

Acesse o projeto: [https://mundoong.onrender.com](https://mundoong.onrender.com?utm_source=chatgpt.com)

Repositório: [https://github.com/thaylonkkjjk/elopetss](https://github.com/thaylonkkjjk/elopetss?utm_source=chatgpt.com)

### Sumário

* Objetivo do projeto

* Público-alvo

* Funcionalidades

* Tecnologias utilizadas

* Arquitetura do sistema

* Fluxogramas do sistema

* Banco de dados

* Autenticação e segurança

* Rotas da aplicação

* Serviços externos

* Instalação e execução

* Testes e validações

* Hospedagem

* Limitações e pontos de atenção

* Melhorias futuras

* Impacto social

* Identificação acadêmica

* Considerações finais

### 1\. Objetivo do projeto

O objetivo do Mundo ONG é utilizar a tecnologia para facilitar a comunicação entre organizações de proteção animal e pessoas interessadas em contribuir com essa causa.

A plataforma busca ampliar a visibilidade das ONGs, facilitar a divulgação de animais disponíveis para adoção e tornar mais acessível a publicação de necessidades, como pedidos de ração, medicamentos, itens e outras formas de ajuda.

A adoção não é realizada diretamente pelo sistema. O site apresenta as informações dos animais e disponibiliza os meios de contato da ONG responsável, permitindo que o interessado converse diretamente com a organização e dê continuidade ao processo.

### 2\. Público-alvo

* ONGs e organizações de proteção animal;

* Pessoas interessadas em adotar animais de forma responsável;

* Pessoas que desejam ajudar organizações de proteção animal;

* Administradores responsáveis pela análise de cadastros e moderação da plataforma.

### 3\. Funcionalidades

### 3.1 Visitantes

* Visualizar animais disponíveis para adoção;

* Pesquisar publicações por nome, raça, título e cidade, conforme a página;

* Filtrar animais por porte e sexo;

* Consultar pedidos de ajuda publicados pelas ONGs;

* Visualizar organizações cadastradas e seus perfis;

* Consultar os meios de contato disponibilizados pelas organizações;

* Denunciar publicações que apresentem possíveis problemas;

* Consultar animais que já foram marcados como adotados.

### 3.2 ONGs

* Solicitar cadastro na plataforma por meio de formulário próprio;

* Consultar dados cadastrais de uma empresa a partir do CNPJ;

* Confirmar o endereço de e-mail por código;

* Aguardar a análise e aprovação de um administrador;

* Acessar a área da ONG após a aprovação;

* Criar publicações de adoção e pedidos de ajuda;

* Adicionar imagens às publicações;

* Editar e excluir as próprias publicações;

* Marcar um animal como adotado;

* Gerenciar informações do perfil e imagem de identificação;

* Cadastrar, editar, ativar e remover meios de contato;

* Alterar determinados dados de perfil mediante confirmação por e-mail;

* Recuperar a senha por código enviado ao e-mail.

### 3.3 Administradores

* Acessar o painel administrativo;

* Consultar solicitações de cadastro de ONGs;

* Aprovar ou rejeitar solicitações;

* Consultar organizações cadastradas;

* Gerenciar ou desativar organizações;

* Consultar publicações de diferentes ONGs;

* Moderar publicações;

* Consultar denúncias agrupadas por publicação e por motivo;

* Excluir uma publicação ou descartar suas denúncias, mantendo-a ativa;

* Consultar animais marcados como adotados;

* Consultar histórico de login;

* Acompanhar registros de ações administrativas.

### 4\. Tecnologias utilizadas

| Área                                      | Tecnologia                 |
| ----------------------------------------- | -------------------------- |
| Frontend                                  | React 19                   |
| Linguagem principal                       | TypeScript                 |
| Ferramenta de desenvolvimento e build     | Vite                       |
| Estilização                               | Tailwind CSS               |
| Componentes de interface                  | shadcn/ui e Radix UI       |
| Roteamento                                | Wouter                     |
| Comunicação entre frontend e backend      | tRPC                       |
| Gerenciamento de requisições              | TanStack React Query       |
| Backend                                   | Node.js                    |
| Servidor HTTP                             | Express                    |
| Banco de dados                            | PostgreSQL                 |
| Serviço de banco de dados e armazenamento | Supabase                   |
| Autenticação e hash de senhas             | Cookies de sessão e bcrypt |
| Envio de e-mails                          | API HTTP da Brevo          |
| Consulta de CNPJ                          | BrasilAPI                  |
| Testes automatizados                      | Vitest                     |
| Hospedagem                                | Render                     |

### 4.1 Principais tecnologias

React e TypeScript: utilizados para construir a interface em componentes e organizar os dados e funcionalidades com tipagem.

Vite: responsável pelo ambiente de desenvolvimento e pela geração dos arquivos do frontend para produção.

Node.js e Express: utilizados na execução do backend e no atendimento das requisições da aplicação.

tRPC: realiza a comunicação entre frontend e backend com procedimentos tipados, reduzindo divergências entre os dados enviados e recebidos.

Supabase: fornece o banco PostgreSQL e o armazenamento de imagens por meio do Supabase Storage.

Brevo: realiza o envio de mensagens transacionais, como códigos de confirmação, recuperação de senha e avisos de aprovação.

### 5\. Arquitetura do sistema

O Mundo ONG utiliza uma arquitetura dividida em frontend, backend e serviços de armazenamento.

* Frontend: apresenta as páginas, formulários, filtros, painéis e demais elementos com os quais os usuários interagem.

* Backend: recebe as solicitações, aplica as regras de negócio, verifica permissões e realiza operações de leitura e gravação.

* Banco de dados: armazena os cadastros, publicações, contatos, denúncias e históricos.

* Armazenamento: guarda as imagens utilizadas nas publicações e nos perfis.

* Serviços externos: apoiam a consulta de CNPJ e o envio de e-mails.

### 5.1 Diagrama da arquitetura

```mermaid
flowchart TD
    A[Visitante, ONG ou Administrador] --> B[Frontend React]
    B --> C[Wouter e React Query]
    C --> D[tRPC]
    D --> E[Backend Node.js e Express]
    E --> F[Regras de negócio e validações]
    F --> G[Camada de acesso ao Supabase]
    G --> H[(PostgreSQL)]
    G --> I[Supabase Storage]
    F --> J[BrasilAPI]
    F --> K[API HTTP da Brevo]
```

### 5.2 Estrutura de pastas

```text
Mundo ONG/
│
├── client/
│   ├── public/
│   └── src/
│       ├── components/
│       │   ├── admin/
│       │   └── ui/
│       ├── contexts/
│       ├── hooks/
│       ├── lib/
│       ├── pages/
│       ├── App.tsx
│       ├── const.ts
│       ├── index.css
│       └── main.tsx
│
├── server/
│   ├── _core/
│   ├── routers/
│   ├── email.ts
│   ├── cpfCnpj.ts
│   ├── routers.ts
│   └── supabase.ts
│
├── shared/
│   ├── _core/
│   ├── const.ts
│   └── types.ts
│
├── package.json
├── pnpm-lock.yaml
├── tsconfig.json
├── vite.config.ts
└── vitest.config.ts
```

Descrição das pastas:

* `client/`: contém o frontend da aplicação.

* `client/src/pages/`: reúne as páginas e telas do sistema.

* `client/src/components/`: contém componentes reutilizáveis específicos do projeto.

* `client/src/components/admin/`: componentes utilizados no painel administrativo.

* `client/src/components/ui/`: componentes de interface baseados em shadcn/ui e Radix UI.

* `client/src/hooks/`: hooks utilitários do React.

* `client/src/lib/`: funções auxiliares e configuração da comunicação com o backend.

* `client/src/contexts/`: contextos compartilhados da aplicação.

* `server/`: contém o backend e as regras de negócio.

* `server/_core/`: reúne a infraestrutura do servidor, como inicialização, contexto, cookies, ambiente e integração com Vite.

* `server/routers/`: contém os procedimentos da API.

* `server/supabase.ts`: concentra as operações de acesso ao banco de dados e ao armazenamento.

* `server/email.ts`: implementa os modelos e o envio de e-mails.

* `server/cpfCnpj.ts`: contém validações e consulta de dados de CPF/CNPJ.

* `shared/`: reúne tipos, constantes e definições compartilhadas entre frontend e backend.

### 6\. Fluxogramas do sistema

Os fluxogramas a seguir representam os principais processos implementados na plataforma.

### 6.1 Fluxo geral de utilização

```mermaid
flowchart TD
    A([Início]) --> B[Acessar o Mundo ONG]
    B --> C{Tipo de usuário}
    C -->|Visitante| D[Consultar adoções, pedidos de ajuda e ONGs]
    D --> E[Visualizar publicação ou perfil]
    E --> F[Consultar formas de contato]
    F --> G[Conversar diretamente com a ONG]
    C -->|ONG| H[Realizar login]
    H --> I[Acessar área da ONG]
    I --> J[Gerenciar perfil e publicações]
    C -->|Administrador| K[Realizar login administrativo]
    K --> L[Acessar painel administrativo]
    L --> M[Analisar cadastros e moderar conteúdo]
```

### 6.2 Fluxo de cadastro e aprovação de ONG

```mermaid
flowchart TD
    A([Início]) --> B[ONG acessa o formulário de cadastro]
    B --> C[Informa o CNPJ]
    C --> D[Consulta de dados na BrasilAPI]
    D --> E[Preenche os demais dados]
    E --> F[Envia o cadastro]
    F --> G[Cadastro salvo como pendente]
    G --> H[Envio de código de confirmação por e-mail]
    H --> I[ONG informa o código]
    I --> J{Código válido e dentro do prazo?}
    J -->|Não| H
    J -->|Sim| K[Confirmação do e-mail]
    K --> L[Cadastro fica disponível para análise]
    L --> M{Administrador analisa}
    M -->|Aprova| N[ONG passa para a base de aprovadas]
    N --> O[Envio de e-mail de aprovação]
    O --> P[ONG pode acessar sua área]
    M -->|Rejeita| Q[Solicitação rejeitada]
    P --> R([Fim])
    Q --> R
```

### 6.3 Fluxo de criação de publicação

```mermaid
flowchart TD
    A([Início]) --> B[ONG realiza login]
    B --> C[Acessa sua área]
    C --> D[Seleciona criar publicação]
    D --> E{Tipo de publicação}
    E -->|Adoção| F[Preenche os dados do animal]
    E -->|Pedido de ajuda| G[Preenche os dados da necessidade]
    F --> H[Adiciona descrição e imagem]
    G --> H
    H --> I[Backend valida os dados]
    I --> J[Publicação é salva no Supabase]
    J --> K[Publicação fica disponível nas páginas públicas]
    K --> L([Fim])
```

### 6.4 Fluxo de denúncia e moderação

```mermaid
flowchart TD
    A([Início]) --> B[Visitante acessa uma publicação]
    B --> C[Seleciona a opção de denúncia]
    C --> D[Escolhe o motivo]
    D --> E[Denúncia é registrada]
    E --> F[Administrador consulta a fila de denúncias]
    F --> G[Analisa a publicação]
    G --> H{Qual ação será tomada?}
    H -->|Conteúdo irregular| I[Administrador exclui a publicação]
    H -->|Publicação adequada| J[Administrador descarta as denúncias]
    I --> K[Registro atualizado]
    J --> K
    K --> L([Fim])
```

### 6.5 Fluxo de marcação de animal adotado

```mermaid
flowchart TD
    A([Início]) --> B[ONG acessa suas publicações]
    B --> C[Seleciona um animal]
    C --> D[Marca como adotado]
    D --> E[Backend atualiza o status e a data]
    E --> F[Publicação deixa a listagem de adoção]
    F --> G[Animal aparece na página de adotados]
    G --> H[Registro continua disponível no painel da ONG]
    H --> I([Fim])
```

### 6.6 Fluxo de recuperação de senha

```mermaid
flowchart TD
    A([Início]) --> B[Usuário solicita recuperação]
    B --> C[Informa o e-mail cadastrado]
    C --> D[Sistema gera código]
    D --> E[Brevo envia o código por e-mail]
    E --> F[Usuário informa o código e a nova senha]
    F --> G{Código válido e dentro do prazo?}
    G -->|Não| H[Exibe mensagem de erro]
    G -->|Sim| I[Backend atualiza o hash da senha]
    I --> J[Recuperação concluída]
    H --> F
    J --> K([Fim])
```

### 7\. Banco de dados

O sistema utiliza o PostgreSQL disponibilizado pelo Supabase. Os dados são organizados em tabelas responsáveis por armazenar organizações, usuários administrativos, publicações, contatos, denúncias e históricos.

### 7.1 Tabelas

A estrutura documentada do projeto possui as seguintes tabelas:

| Tabela              | Finalidade                                          |
| ------------------- | --------------------------------------------------- |
| ongs_pending        | Armazena os cadastros de ONGs que aguardam análise. |
| ongs_approved       | Armazena os dados das ONGs aprovadas.               |
| admin_users         | Armazena as contas de administradores.              |
| ong_posts           | Armazena publicações de adoção e pedidos de ajuda.  |
| ong_contact_methods | Armazena os meios de contato das ONGs.              |
| post_reports        | Armazena denúncias feitas sobre publicações.        |
| login_history       | Registra os acessos de ONGs e administradores.      |
| post_history        | Mantém o histórico de alterações das publicações.   |
| admin_logs          | Registra ações realizadas no painel administrativo. |

### 7.2 Diagrama Entidade-Relacionamento (DER)

O diagrama apresenta as principais entidades e os relacionamentos identificados no banco de dados. As ligações indicadas representam as chaves estrangeiras existentes entre as tabelas.

```mermaid
erDiagram
    ONGS_APPROVED ||--o{ ONG_POSTS : possui
    ONGS_APPROVED ||--o{ ONG_CONTACT_METHODS : possui
    ONG_POSTS ||--o{ POST_REPORTS : recebe

    ONGS_PENDING {
        uuid id PK
        varchar name
        text description
        varchar email
        varchar phone
        varchar city
        varchar state
        varchar status
        text website
        text instagram
        text password_hash
        boolean email_confirmed
        text cnpj
        text responsible_name
        text responsible_cpf
        timestamp created_at
        timestamp updated_at
    }

    ONGS_APPROVED {
        uuid id PK
        text name
        text description
        text email
        text phone
        text city
        text state
        text password_hash
        text website
        text instagram
        boolean is_active
        text banner_url
        text avatar_url
        boolean email_confirmed
        text cnpj
        text responsible_name
        text responsible_cpf
        timestamptz last_login_at
        timestamp created_at
        timestamp updated_at
    }

    ADMIN_USERS {
        uuid id PK
        varchar email
        varchar password_hash
        varchar name
        boolean is_active
        timestamptz last_login_at
        timestamp created_at
        timestamp updated_at
    }

    ONG_POSTS {
        uuid id PK
        uuid ong_id FK
        text type
        text title
        text description
        text items
        text image_url
        boolean is_urgent
        boolean is_active
        boolean is_adopted
        timestamptz adopted_at
        text pet_name
        text pet_age
        text pet_breed
        text pet_gender
        text pet_size
        text pet_color
        boolean pet_vaccinated
        boolean pet_castrated
        timestamp created_at
        timestamp updated_at
    }

    ONG_CONTACT_METHODS {
        uuid id PK
        uuid ong_id FK
        text type
        text label
        text value
        boolean enabled
        integer sort_order
        timestamptz created_at
        timestamptz updated_at
    }

    POST_REPORTS {
        uuid id PK
        uuid post_id FK
        text reporter_key
        text reason
        timestamp created_at
    }

    LOGIN_HISTORY {
        uuid id PK
        text actor_type
        uuid actor_id
        text actor_email
        timestamptz created_at
    }

    POST_HISTORY {
        uuid id PK
        uuid post_id
        uuid ong_id
        text action
        jsonb snapshot
        timestamptz changed_at
    }

    ADMIN_LOGS {
        uuid id PK
        text admin_email
        text action
        text target_type
        text target_id
        text target_name
        text notes
        timestamp created_at
    }
```

### 7.3 Relacionamentos

| Tabela de origem    | Coluna  | Tabela referenciada | Coluna |
| ------------------- | ------- | ------------------- | ------ |
| ong_posts           | ong_id  | ongs_approved       | id     |
| ong_contact_methods | ong_id  | ongs_approved       | id     |
| post_reports        | post_id | ong_posts           | id     |

As demais associações utilizadas pela aplicação não foram representadas como chaves estrangeiras no diagrama quando não havia uma constraint correspondente identificada no banco.

### 7.4 Principais tipos de dados

| Tipo        | Descrição                                   |
| ----------- | ------------------------------------------- |
| uuid        | Identificador único de um registro.         |
| text        | Armazenamento de textos.                    |
| varchar     | Texto com tamanho variável.                 |
| boolean     | Valor lógico: verdadeiro ou falso.          |
| integer     | Número inteiro.                             |
| timestamp   | Data e hora sem informação de fuso horário. |
| timestamptz | Data e hora com informação de fuso horário. |
| jsonb       | Dados estruturados no formato JSON.         |

### 7.5 Armazenamento de imagens

O Supabase Storage é utilizado para guardar imagens de publicações, banners, avatares e elementos visuais relacionados aos e-mails.

O bucket utilizado pela aplicação é `elopets-images`. O backend recebe a imagem, realiza o envio ao Storage e armazena no banco a URL correspondente.

### 8\. Autenticação e segurança

O sistema possui fluxos de autenticação separados para ONGs e administradores.

Entre os mecanismos implementados estão:

* Armazenamento de senhas utilizando hash com `bcrypt`;

* Cookies de sessão configurados com a opção `httpOnly`;

* Verificação de sessão no backend;

* Verificação de propriedade antes de permitir que uma ONG altere ou exclua suas próprias publicações;

* Verificação de permissões administrativas em operações restritas;

* Confirmação de endereço de e-mail por código;

* Recuperação de senha por código enviado ao e-mail;

* Validação dos dígitos verificadores de CPF e CNPJ;

* Remoção de campos sensíveis das respostas públicas das ONGs;

* Registro de histórico de login e de ações administrativas.

### 8.1 Controle de acesso

As operações de gerenciamento verificam se a solicitação pertence à ONG responsável pelo recurso ou se foi realizada por um administrador autorizado. Dessa forma, uma ONG não deve conseguir editar ou excluir publicações pertencentes a outra organização.

### 8.2 Códigos por e-mail

Os códigos utilizados nos fluxos de confirmação, recuperação de senha e alteração de determinados dados possuem seis dígitos e prazo de validade de 15 minutos, conforme a implementação do backend.

### 8.3 Observação técnica

Na implementação atual, os dados do cookie de sessão são codificados em Base64. Base64 é uma forma de codificação, não uma criptografia nem uma assinatura digital. Por isso, essa implementação deve ser considerada uma limitação de segurança e pode ser aprimorada com um mecanismo de sessão assinado e validado criptograficamente no servidor.

A página de gerenciamento de administradores (`/ssenhas`) ta        text type
        text title
        text description
        text items
        text image_url
        boolean is_urgent
        boolean is_active
        timestamp created_at
        timestamp updated_at
        text pet_name
        text pet_age
        text pet_breed
        text pet_gender
        text pet_size
        text pet_color
        boolean pet_vaccinated
        boolean pet_castrated
    }

    ONG_CONTACT_METHODS {
        uuid id PK
        uuid ong_id FK
        text type
        text label
        text value
        boolean enabled
        integer sort_order
        timestamptz created_at
        timestamptz updated_at
    }

    POST_REPORTS {
        uuid id PK
        uuid post_id FK
        text reporter_key
        text reason
        timestamp created_at
    }

    LOGIN_HISTORY {
        uuid id PK
        text actor_type
        uuid actor_id
        text actor_email
        timestamptz created_at
    }

    POST_HISTORY {
        uuid id PK
        uuid post_id
        uuid ong_id
        text action
        jsonb snapshot
        timestamptz changed_at
    }

    ADMIN_LOGS {
        uuid id PK
        text admin_email
        text action
        text target_type
        text target_id
        text target_name
        text notes
        timestamp created_at
    }
```

### 7.2 Relacionamentos confirmados

Foram identificadas três chaves estrangeiras cadastradas no Supabase:

| Tabela de origem | Coluna | Tabela referenciada | Coluna |
|---|---|---|---|
| `ong_posts` | `ong_id` | `ongs_approved` | `id` |
| `ong_contact_methods` | `ong_id` | `ongs_approved` | `id` |
| `post_reports` | `post_id` | `ong_posts` | `id` |

Observação: as demais tabelas também aparecem no DER, mas não possuem relacionamentos por chave estrangeira identificados nas consultas realizadas. Por isso, não foram desenhadas ligações adicionais. A ausência de uma chave estrangeira cadastrada não significa necessariamente que não exista uma relação lógica utilizada pela aplicação.

### 7.3 Tipos de dados utilizados

| Tipo | Descrição |
|---|---|
| `uuid` | Identificadores únicos dos registros. |
| `text` | Armazenamento de textos. |
| `character varying` | Armazenamento de textos com tamanho variável. |
| `boolean` | Valores verdadeiro ou falso. |
| `integer` | Valores numéricos inteiros. |
| `timestamp without time zone` | Data e hora sem informação de fuso horário. |
| `timestamp with time zone` | Data e hora com informação de fuso horário. |
| `jsonb` | Armazenamento de dados estruturados em formato JSON. |

### 7.4 Armazenamento de imagens

O projeto utiliza o Supabase Storage para armazenar imagens de publicações, banners e fotos de perfil das ONGs.

O bucket utilizado é:

`elopets-images`

As imagens são enviadas pelo backend e suas URLs são armazenadas nos registros correspondentes.

---

## 8. Autenticação e segurança

O sistema possui autenticação separada para ONGs e administradores.

Entre os recursos implementados estão:

- Senhas armazenadas com hash utilizando bcrypt.
- Cookies de sessão com configuração `httpOnly`.
- Controle de acesso para operações administrativas.
- Verificação de propriedade das publicações antes de permitir alterações.
- Confirmação de e-mail por código.
- Recuperação de senha por código enviado ao e-mail.
- Validação de CPF e CNPJ.
- Remoção de informações sensíveis das respostas públicas das ONGs.
- Registro de histórico de login e ações administrativas.

O código também utiliza verificações internas para garantir que uma ONG só possa editar ou excluir suas próprias publicações, salvo operações realizadas por administradores autorizados.

**Observação técnica:** a implementação atual descrita no código utiliza um cookie com dados de sessão codificados em Base64. Base64 não é criptografia nem assinatura digital. A proteção de autorização depende das verificações realizadas no backend.

---


## 9. Rotas da aplicação

| Rota | Funcionalidade |
|---|---|
| `/` | Página inicial. |
| `/adocao` | Listagem de publicações de adoção. |
| `/adocao/:id` | Página de detalhe de animal. |
| `/ajuda` | Listagem de pedidos de ajuda. |
| `/ajuda/:id` | Detalhes de um pedido de ajuda. |
| `/ongs` | Listagem de ONGs aprovadas. |
| `/ongs/:id` | Perfil público de uma ONG. |
| `/ongs/cadastrar` | Cadastro de ONG. |
| `/ong-login` | Login de ONG. |
| `/ong-dashboard` | Painel da ONG. |
| `/admin` | Painel administrativo. |
| `/ssenhas` | Página de gerenciamento de administradores. |
| `/termos-de-uso` | Termos de uso. |
| `/politica-de-privacidade` | Política de privacidade. |

---

## 10. Serviços externos

### Supabase

Responsável pelo banco de dados PostgreSQL e pelo armazenamento de imagens.

### BrasilAPI

Utilizada para consultar informações de empresas por meio do CNPJ durante o cadastro de uma ONG.

### Brevio (via SMPT)

Utilizado para envio de mensagens de confirmação de e-mail, aprovação de cadastro, recuperação de senha e confirmação de alterações de perfil.

### Render

Plataforma utilizada para hospedar a aplicação.

---

## 11. Instalação e execução

### Pré-requisitos

- Node.js.
- pnpm.
- Conta e projeto configurados no Supabase.
- Variáveis de ambiente necessárias para o funcionamento do sistema.

### Clonar o repositório

```bash
git clone https://github.com/thaylonkkjjk/elopetss.git
```

### Acessar a pasta

```bash
cd elopetss
```

### Instalar as dependências

```bash
pnpm install
```

### Configurar as variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto e configure as variáveis necessárias:

```env
SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=
JWT_SECRET=
GMAIL_USER=
GMAIL_APP_PASSWORD=
EMAIL_FROM=
SITE_URL=
DATABASE_URL=
```

As credenciais devem ser preenchidas com os valores correspondentes ao ambiente configurado. Não compartilhe o arquivo `.env` nem publique chaves privadas no GitHub.

### Executar em desenvolvimento

```bash
pnpm run dev
```

O servidor de desenvolvimento utiliza a porta 3000, quando disponível.

### Gerar build de produção

```bash
pnpm run build
```

### Executar a versão de produção

```bash
pnpm run start
```

### Verificar os tipos TypeScript

```bash
pnpm run check
```

### Executar os testes

```bash
pnpm run test
```

### Formatar o código

```bash
pnpm run format
```

---

## 12. Testes e validações

O projeto utiliza Vitest para execução de testes automatizados.

Também estão disponíveis comandos para:

- Verificação de tipos com TypeScript.
- Execução dos testes.
- Formatação do código.
- Geração do build de produção.

Esses recursos auxiliam na identificação de problemas durante o desenvolvimento e na manutenção do sistema.

---

## 13. Hospedagem

O Mundo ONG está hospedado na plataforma Render e utiliza o Supabase como serviço de banco de dados e armazenamento.

**Endereço da aplicação:**

https://mundoong.onrender.com

No plano gratuito da Render, o serviço pode entrar em inatividade após um período sem acessos. Por isso, a primeira abertura depois desse período pode apresentar um tempo de carregamento maior.

---

## 14. Limitações e pontos de atenção

Algumas funcionalidades possuem limitações conhecidas na implementação atual:

- A página de detalhes `/adocao/:id` utiliza dados de demonstração; o fluxo real de visualização de publicações abre o detalhe dentro do perfil da ONG.
- Os números estatísticos exibidos na página inicial utilizam dados de exemplo.
- O chat flutuante apresenta respostas de um FAQ pré-programado, não sendo uma inteligência artificial.
- A página `/ssenhas` possui uma proteção baseada em uma chave fixa no código do frontend, que não deve ser considerada um mecanismo seguro de autorização administrativa.
- A adoção é realizada por contato direto entre o interessado e a ONG, sem transação de adoção dentro da plataforma.

Esses pontos podem ser considerados em futuras atualizações do projeto.

---

## 15. Melhorias futuras

Entre as possibilidades de evolução do Mundo ONG estão:

- Aprimorar a segurança do gerenciamento de administradores.
- Implementar estatísticas reais na página inicial.
- Desenvolver um sistema de notificações.
- Melhorar os filtros e mecanismos de pesquisa.
- Ampliar os recursos de acessibilidade.
- Criar relatórios administrativos mais detalhados.
- Implementar novas ferramentas de acompanhamento das publicações.
- Aprimorar os recursos de comunicação entre visitantes e organizações.

---

## 16. Impacto social

O Mundo ONG foi desenvolvido com a proposta de utilizar a tecnologia como ferramenta de apoio à proteção animal.

A plataforma busca facilitar a divulgação de animais disponíveis para adoção, ampliar a visibilidade de organizações não governamentais e aproximar pessoas interessadas em contribuir com a causa.

Por meio da divulgação de pedidos de ajuda e da disponibilização dos contatos das organizações, o projeto também procura incentivar a participação da comunidade.

---

## 17. Identificação acadêmica

**Instituição de ensino:** EE Professor Roldão Lopes de Barros

**Turma:** 3º DT

**Curso:** Técnico em Desenvolvimento de Sistemas

**Projeto:** Mundo ONG

**Professor(a) auxiliar:** Juliet

**Integrantes do grupo:**

1. Thaylon 
2. Mateus 
3. Guilherme Borges
4. Eduardo Souza
5. Tamires 
6. Diego 

**Ano:** 2026

---

## 18. Considerações finais

O desenvolvimento do Mundo ONG representa a aplicação dos conhecimentos adquiridos durante o curso Técnico em Desenvolvimento de Sistemas, envolvendo desenvolvimento  frontend, backend, banco de dados, integração com serviços externos e organização de sistemas web.

A plataforma reúne recursos para aproximar ONGs de proteção animal da comunidade, facilitando a divulgação de animais para adoção e de pedidos de ajuda.

Dessa forma, o projeto demonstra como a tecnologia pode ser utilizada para apoiar iniciativas sociais e contribuir com a conscientização sobre a proteção animal.

---

**Mundo ONG — Tecnologia conectando pessoas e organizações pela proteção animal. 🐾**
