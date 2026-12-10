# StudyCollab — Plataforma Acadêmica Colaborativa para Universitários

Plataforma web colaborativa para estudantes universitários, independente de vínculo institucional: turmas
personalizadas, projetos colaborativos, repositório de arquivos, mural de publicações e mensagens diretas em um
único ambiente. Projeto de Iniciação Científica (PIVIC — Programa Institucional Voluntário de Iniciação
Científica), UMC — Engenharia de Software, setembro/2025 a agosto/2026.

**Autora:** Beatriz Oliveira
**Orientação:** Profa. Me. Vanessa Gomes Albuquerque

## Tecnologias

HTML · CSS · JavaScript (front-end) · Node.js + Express (back-end/API REST) · MySQL · JWT · bcrypt · OAuth 2.0
(login social via Google) · multer (upload de arquivos) · Figma (prototipação)

## Funcionalidades

- **Autenticação:** cadastro e login por e-mail e senha, login social via Google (OAuth 2.0) e recuperação de
  senha por e-mail. O login salva o token JWT e as páginas internas verificam a sessão automaticamente.
- **Turmas:** criação e administração de turmas, com código de convite único, promoção e remoção de membros.
- **Projetos:** criação e colaboração em projetos, com status, etiquetas (tags) e adição de colaboradores por
  busca textual.
- **Mural:** publicações vinculadas a turmas ou projetos, com anexos de imagem ou arquivo e comentários.
- **Repositório:** arquivos pessoais, de turma ou de projeto, com upload e download reais.
- **Mensagens:** mensagens diretas entre usuários, com suporte a anexos.
- **Perfil:** edição de perfil, incluindo foto, e exclusão de conta.

### Planejado / fora do escopo

- Ambiente de execução e teste de código para programadores (previsto na proposta inicial, não implementado).
- Assistência de IA (prevista na proposta inicial, não implementada).
- Testes de usabilidade com usuários reais e coleta de dados quantitativos de uso (direção para trabalhos
  futuros, conforme o relatório final).
- Atualização do levantamento bibliográfico e diagramas de caso de uso (pendentes, conforme "O que falta no
  projeto?").

## Relacionamentos

| Relação | Tipo | Como está implementado |
|---|---|---|
| Usuário — Turma | N:N | `turma_membros` (com papel do membro) |
| Turma — Projeto | 1:N | `projetos` guardam a turma |
| Projeto — Colaborador | N:N | `projeto_colaboradores` |
| Turma/Projeto — Publicação | 1:N | `publicacoes` guardam turma ou projeto |
| Publicação — Comentário | 1:N | `comentarios` guardam a publicação |
| Usuário — Mensagem | 1:N | `mensagens` guardam remetente e destinatário |

Entidades: Usuário, Turma, Projeto, Publicação, Repositório, Mensagem e Comentário.

## Metodologia

Pesquisa aplicada com duas frentes: revisão bibliográfica sistemática (16 artigos científicos sobre tecnologia
educacional, ambientes virtuais de aprendizagem e aprendizagem colaborativa) e desenvolvimento técnico com
abordagem híbrida — Design Centrado no Usuário (DCU) com processo iterativo e incremental inspirado em
metodologias ágeis. Etapas: levantamento de requisitos, prototipação das interfaces no Figma, desenvolvimento
das interfaces responsivas, modelagem do banco de dados, desenvolvimento da API REST, CRUD de cada entidade,
integração entre as camadas e testes funcionais de qualidade ao final de cada ciclo.

Em relação à proposta inicial, que previa React.js com TailwindCSS e MongoDB ou PostgreSQL, optou-se por
HTML, CSS e JavaScript no front-end e por MySQL, mantendo-se a arquitetura em camadas.

## Diagramas

Os diagramas (DER, casos de uso e atividades) estão no relatório final e na pasta `Diagramas UML/` do projeto,
e são mantidos pela autora — não estão neste repositório.

## Como executar

Pré-requisitos: **Node.js 18+** e **MySQL 8+**.

### 1. Back-end (API)

```bash
cd studycollab/backend
npm install
# crie o arquivo .env com as credenciais do seu MySQL (ex.: DB_PASSWORD)
mysql -u root -p < ../"Banco de dados"/schema.sql
npm run dev
```

A API sobe em `http://localhost:3000`. Teste com `curl http://localhost:3000/api/health` — a resposta é
`{"status":"ok","mensagem":"API do Sistema Colaborativo no ar."}`.

### 2. Front-end (páginas do site)

O front-end precisa ser servido por um servidor local (abrir os `.html` direto não funciona por causa de CORS):

```bash
cd studycollab/frontend
npx serve -l 8080
```

Acesse `http://localhost:8080/index.html`. O front-end espera a API em `http://localhost:3000/api`
(constante `API_BASE_URL` em `frontend/js/api.js`).

## Endpoints principais

| Método | Rota | Descrição | Autenticação |
|---|---|---|---|
| `POST` | `/api/usuarios/cadastro` | Criar conta | Não |
| `POST` | `/api/usuarios/login` | Login | Não |
| `GET` | `/api/usuarios/me` | Perfil do usuário logado | Sim |
| `POST` | `/api/turmas` | Criar turma | Sim |
| `GET` | `/api/turmas` | Listar minhas turmas | Sim |
| `POST` | `/api/turmas/entrar` | Entrar em turma via código | Sim |
| `POST` | `/api/projetos` | Criar projeto | Sim |
| `GET` | `/api/projetos?turma_id=` | Listar projetos | Sim |
| `POST` | `/api/publicacoes` | Publicar no mural | Sim |
| `GET` | `/api/publicacoes?turma_id=\|projeto_id=` | Listar publicações | Sim |
| `POST` | `/api/comentarios` | Comentar publicação | Sim |
| `POST` | `/api/repositorios` | Criar repositório | Sim |
| `POST` | `/api/repositorios/:id/arquivos` | Registrar/enviar arquivo | Sim |
| `POST` | `/api/mensagens` | Enviar mensagem | Sim |
| `GET` | `/api/mensagens/conversa/:usuarioId` | Histórico de conversa | Sim |

Rotas protegidas exigem o header `Authorization: Bearer <token>`, obtido no cadastro/login.

## Estrutura

```
studycollab/
├── frontend/               páginas HTML/CSS/JS (index, cadastro, login, feed, projetos,
│                           projeto-detalhe, repositorio, mensagens, perfil, turma-config)
│   ├── js/                 api.js (Auth + API_BASE_URL), feed, projetos, mensagens, perfil...
│   ├── css/                styles.css (tokens de cor e tipografia)
│   └── partials/           sidebar.html, topbar.html
├── backend/                API REST em Node.js/Express
│   ├── config/             database.js (pool MySQL), upload.js (multer)
│   ├── controllers/        usuario, turma, projeto, publicacao, comentario, repositorio, mensagem
│   ├── routes/             endpoints de cada entidade
│   ├── middleware/         auth.js (verificação de JWT)
│   ├── server.js           ponto de entrada (porta 3000)
│   └── package.json        express, mysql2, jsonwebtoken, bcryptjs, multer, cors, dotenv
└── Banco de dados/
    ├── schema.sql          banco sistema_colaborativo (11 tabelas)
    ├── schema2.sql         migração da tabela redefinicoes_senha
    └── der.png / der.svg   diagrama entidade-relacionamento
```

Banco de dados `sistema_colaborativo` (11 tabelas): usuarios, turmas, turma_membros, projetos,
projeto_colaboradores, publicacoes, comentarios, repositorios, arquivos, mensagens, redefinicoes_senha.

## Identidade visual

Paleta e tipografia documentadas em `frontend/css/styles.css`: **Tinta** `#14213D` (primária), **Marca-texto**
`#F2B705` (destaque), **Musgo** `#4C9A79` (apoio), **Papel** `#FAF7F0` (fundo); fontes **Fraunces** (títulos),
**Inter** (corpo) e **IBM Plex Mono** (códigos de turma, timestamps).

## Autora

Beatriz Oliveira — Engenharia de Software, UMC.
Orientação: Profa. Me. Vanessa Gomes Albuquerque.
