
# Mundo ONG 🐾

Plataforma web desenvolvida para conectar ONGs de proteção animal a pessoas interessadas em adoção responsável e em ajudar organizações que atuam na proteção dos animais.

O Mundo ONG permite que organizações divulguem animais disponíveis para adoção, publiquem pedidos de ajuda e apresentem suas informações e formas de contato. A plataforma também possui um painel administrativo para análise de cadastros, gerenciamento de organizações e moderação de publicações.

**Acesse o projeto:** https://mundoong.onrender.com

**Repositório:** https://github.com/thaylonkkjjk/elopetss

---

## 1. Objetivo do projeto

O objetivo do Mundo ONG é utilizar a tecnologia para facilitar a comunicação entre ONGs de proteção animal e a comunidade.

A plataforma busca ampliar a visibilidade das organizações, facilitar a divulgação de animais disponíveis para adoção e tornar mais acessível a divulgação de necessidades e pedidos de ajuda.

A adoção não é realizada diretamente pelo sistema. A plataforma apresenta as publicações e disponibiliza os meios de contato da ONG responsável para que os interessados possam conversar diretamente com a organização.

## 2. Público-alvo

- ONGs e organizações de proteção animal.
- Pessoas interessadas em adoção responsável.
- Pessoas que desejam contribuir com organizações de proteção animal.
- Administradores responsáveis pelo gerenciamento da plataforma.

## 3. Funcionalidades

### 3.1 Visitantes

- Visualizar animais disponíveis para adoção.
- Pesquisar publicações por nome, raça e cidade.
- Filtrar animais por porte e sexo.
- Consultar pedidos de ajuda.
- Visualizar informações das ONGs cadastradas.
- Consultar os meios de contato das organizações.
- Denunciar publicações.

### 3.2 ONGs

- Realizar cadastro na plataforma.
- Consultar dados da empresa pelo CNPJ.
- Confirmar o endereço de e-mail por código.
- Aguardar aprovação do administrador.
- Acessar um painel exclusivo após a aprovação.
- Criar publicações de adoção e pedidos de ajuda.
- Editar e excluir suas próprias publicações.
- Gerenciar informações do perfil.
- Cadastrar e gerenciar formas de contato.
- Enviar imagens para as publicações e para o perfil.
- Recuperar a senha por código enviado ao e-mail.

### 3.3 Administradores

- Acessar o painel administrativo.
- Visualizar solicitações de cadastro.
- Aprovar ou rejeitar ONGs.
- Consultar organizações cadastradas.
- Gerenciar organizações ativas.
- Visualizar e moderar publicações.
- Consultar denúncias recebidas.
- Consultar histórico de candidaturas.
- Consultar histórico de login.
- Acompanhar registros de ações administrativas.

---

## 4. Tecnologias utilizadas

| Área | Tecnologia |
|---|---|
| Frontend | React 19 |
| Linguagem | TypeScript |
| Ferramenta de desenvolvimento | Vite |
| Estilização | Tailwind CSS |
| Componentes de interface | shadcn/ui e Radix UI |
| Roteamento | Wouter |
| Comunicação com o backend | tRPC |
| Gerenciamento de requisições | React Query |
| Backend | Node.js |
| Servidor | Express |
| Banco de dados | PostgreSQL |
| Banco e armazenamento | Supabase |
| Autenticação e senhas | Cookies de sessão e bcrypt |
| Envio de e-mails | Nodemailer e Gmail SMTP |
| Consulta de CNPJ | BrasilAPI |
| Testes | Vitest |
| Hospedagem | Render |

---

## 5. Arquitetura do sistema

O projeto utiliza uma arquitetura dividida em frontend, backend e banco de dados.

O frontend é responsável pela interface e interação com os usuários. O backend processa as solicitações, executa as regras de negócio e realiza a comunicação com o Supabase por meio das funções de acesso aos dados.

### 5.1 Diagrama da arquitetura

```mermaid
flowchart TD
    A[Usuário] --> B[Frontend React]
    B --> C[tRPC]
    C --> D[Backend Node.js e Express]
    D --> E[Regras de negócio]
    E --> F[Supabase]
    F --> G[(PostgreSQL)]
    F --> H[Supabase Storage]
```

### 5.2 Estrutura de pastas

```text
Mundo Ong/
│
├── client/
│   └── src/
│       ├── pages/
│       ├── components/
│       │   └── ui/
│       ├── hooks/
│       ├── lib/
│       └── contexts/
│
├── server/
│   ├── _core/
│   ├── routers/
│   ├── supabase.ts
│   ├── email.ts
│   └── cpfCnpj.ts
│
├── shared/
│
├── package.json
├── pnpm-lock.yaml
└── README.md
```

**Descrição das pastas:**

- `client/`: contém o frontend da aplicação.
- `pages/`: páginas e telas do sistema.
- `components/`: componentes reutilizáveis da interface.
- `components/ui/`: componentes de interface da biblioteca shadcn/ui.
- `hooks/`: hooks utilitários.
- `lib/`: funções auxiliares e configurações do cliente.
- `contexts/`: contextos compartilhados do React.
- `server/`: contém o backend.
- `server/_core/`: configurações e infraestrutura do servidor.
- `server/routers/`: procedimentos e regras de negócio da API.
- `supabase.ts`: funções de comunicação com o banco de dados e armazenamento.
- `email.ts`: configuração e envio de e-mails.
- `cpfCnpj.ts`: validações e consulta de CPF e CNPJ.
- `shared/`: códigos, tipos e constantes compartilhados entre frontend e backend.

---

## 6. Fluxogramas do sistema

### 6.1 Fluxo geral de utilização

```mermaid
flowchart TD
    A([Início]) --> B[Acessar o Mundo ONG]
    B --> C{Tipo de usuário}

    C -->|Visitante| D[Visualizar adoções e pedidos de ajuda]
    D --> E[Consultar informações da ONG]
    E --> F[Entrar em contato com a organização]

    C -->|ONG| G[Realizar login]
    G --> H[Acessar painel da ONG]
    H --> I[Gerenciar perfil e publicações]

    C -->|Administrador| J[Realizar login administrativo]
    J --> K[Acessar painel administrativo]
    K --> L[Gerenciar ONGs, publicações e denúncias]
```

### 6.2 Fluxo de cadastro e aprovação de ONG

````text
```mermaid
flowchart TD
    A([Início]) --> B[ONG acessa o formulário de cadastro]
    B --> C[Informa o CNPJ]
    C --> D[Consulta de dados pela BrasilAPI]
    D --> E[Preenchimento dos dados restantes]
    E --> F[Envio do cadastro]
    F --> G[Registro na tabela ongs_pending]
    G --> H[Envio de código de confirmação por e-mail]
    H --> I[ONG confirma o e-mail]
    I --> J[Cadastro aguarda análise administrativa]
    J --> K{Administrador analisa}

    K -->|Aprovado| L[Cadastro transferido para ongs_approved]
    L --> M[ONG recebe e-mail de aprovação]
    M --> N[ONG pode acessar o painel]

    K -->|Rejeitado| O[Cadastro rejeitado]
```

### 6.3 Fluxo de publicação

```mermaid
flowchart TD
    A([Início]) --> B[ONG realiza login]
    B --> C[Acessa o painel]
    C --> D[Seleciona criar publicação]
    D --> E{Tipo de publicação}

    E -->|Adoção| F[Preenche informações do animal]
    E -->|Pedido de ajuda| G[Preenche informações da necessidade]

    F --> H[Adiciona descrição e imagem]
    G --> H

    H --> I[Publicação salva no Supabase]
    I --> J[Publicação aparece nas páginas públicas]
    J --> K([Fim])
```

### 6.4 Fluxo de denúncias

```mermaid
flowchart TD
    A([Início]) --> B[Visitante acessa uma publicação]
    B --> C[Seleciona denunciar]
    C --> D[Informa o motivo]
    D --> E[Registro salvo em post_reports]
    E --> F[Administrador acessa o painel]
    F --> G[Consulta as denúncias]
    G --> H{Publicação apresenta problema?}

    H -->|Sim| I[Administrador pode remover a publicação]
    H -->|Não| J[Publicação permanece ativa]

    I --> K([Fim])
    J --> K
```

---

## 7. Banco de dados

O banco de dados utiliza PostgreSQL por meio do Supabase.

A estrutura confirmada no projeto possui 9 tabelas:

| Tabela | Finalidade |
|---|---|
| `ongs_pending` | Armazena cadastros de ONGs que aguardam aprovação. |
| `ongs_approved` | Armazena os dados das ONGs aprovadas. |
| `admin_users` | Armazena os usuários administradores. |
| `ong_posts` | Armazena publicações de adoção e pedidos de ajuda. |
| `ong_contact_methods` | Armazena os meios de contato das ONGs. |
| `post_reports` | Armazena denúncias de publicações. |
| `login_history` | Armazena registros de login. |
| `post_history` | Armazena o histórico de alterações das publicações. |
| `admin_logs` | Armazena registros de ações administrativas. |

### 7.1 Diagrama Entidade-Relacionamento (DER)

O diagrama abaixo foi elaborado com base nas colunas e nos relacionamentos consultados diretamente no Supabase.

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
        timestamp created_at
        timestamp updated_at
        text website
        text instagram
        text password_hash
        boolean email_confirmed
        text confirmation_code
        timestamptz confirmation_code_expires_at
        text cnpj
        text responsible_name
        text responsible_cpf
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
        timestamp created_at
        timestamp updated_at
        text banner_url
        text avatar_url
        boolean email_confirmed
        text confirmation_code
        timestamptz confirmation_code_expires_at
        text reset_code
        timestamptz reset_code_expires_at
        text cnpj
        text responsible_name
        text responsible_cpf
        jsonb profile_change_pending
        text profile_change_code
        timestamptz profile_change_code_expires_at
        timestamptz last_login_at
    }

    ADMIN_USERS {
        uuid id PK
        varchar email
        varchar password_hash
        varchar name
        boolean is_active
        timestamp created_at
        timestamp updated_at
        text reset_code
        timestamptz reset_code_expires_at
        timestamptz last_login_at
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

### Gmail SMTP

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

1. Thaylon Nascimento dos Santos
2. Mateus Dias Rolim
3. Guilherme Borges Coimbra
4. Eduardo Souza Lima
5. Tamires Lemos Nogueira
6. Diego Alves Guimarães

**Ano:** 2026

---

## 18. Considerações finais

O desenvolvimento do Mundo ONG representa a aplicação dos conhecimentos adquiridos durante o curso Técnico em Desenvolvimento de Sistemas, envolvendo desenvolvimento frontend, backend, banco de dados, integração com serviços externos e organização de sistemas web.

A plataforma reúne recursos para aproximar ONGs de proteção animal da comunidade, facilitando a divulgação de animais para adoção e de pedidos de ajuda.

Dessa forma, o projeto demonstra como a tecnologia pode ser utilizada para apoiar iniciativas sociais e contribuir com a conscientização sobre a proteção animal.

---

**Mundo ONG — Tecnologia conectando pessoas e organizações pela proteção animal. 🐾**
