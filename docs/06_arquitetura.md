BLOCO 7 — Arquitetura Geral do Sistema (visão integrada)

Este documento descreve a arquitetura do sistema com base no código real do repositório, integrando frontend, backend e modelo de dados. Informações de infraestrutura (AWS) são tratadas separadamente no BLOCO 6.


1) Visão geral da arquitetura

O sistema PATRI-TECH é um monólito Django que entrega:

- Frontend server-side rendered (Django Templates + SB Admin 2)
- API REST (Django REST Framework)
- Documentação OpenAPI (drf-spectacular)
- Persistência em banco relacional (SQLite em ambiente local)


2) Camada de apresentação (Frontend SSR)

Tecnologias
- Django Templates
- Bootstrap (SB Admin 2)
- Arquivos estáticos em `static/sb-admin-2/`

Estrutura
- Templates globais: `templates/`
- Templates por domínio:
  - `unidades/`
  - `salas/`
  - `bens/`
- Layout base: `base.html`
- Dashboard inicial: `home.html`

Fluxo de navegação principal
1. Dashboard (`/`)
2. Unidades (`/unidades/`)
3. Detalhe da unidade → salas (`/unidades/<pk>/`)
4. Detalhe da sala → bens (`/salas/<pk>/`)
5. Alternativamente, listagem geral de bens (`/bens/`)


3) Camada de controle (Views)

Views SSR (Django Generic Views)
- ListView, DetailView, CreateView, UpdateView, DeleteView
- Domínios:
  - Unidades
  - Salas
  - Bens

As views SSR acessam o banco **diretamente via ORM**, sem passar pela API REST.

Views API (DRF)
- ListCreateAPIView
- RetrieveUpdateDestroyAPIView
- Endpoints sob `/api/`


4) Camada de domínio e dados (Models)

Entidades principais
- Unidade
- Sala
- Bem
- Categoria
- Status

Relacionamentos reais (confirmados pelo código)

- Unidade (1) → (N) Sala
- Unidade (1) → (N) Bem
- Sala (1) → (N) Bem
- Categoria (1) → (N) Bem
- Status (1) → (N) Bem (via API)

Modelo de Bem (domínio patrimonial)
O modelo principal de Bem utilizado no frontend SSR está definido em `bens.models.Bem`:

- `nome` (único)
- `tombo` (único)
- `categoria` → PROTECT
- `unidade` → CASCADE
- `sala` → CASCADE


5) Fluxo de dados (Frontend → Banco)

Exemplo: Detalhe de Sala
- Request: `GET /salas/<pk>/`
- View: `SalaDetailView`
- Query:
  - Busca a sala (`select_related("unidade")`)
  - Busca bens filtrados pela sala
- Renderiza `salas/detail.html` com lista de bens

O frontend SSR **não consome a API REST**.



6) Fluxo de dados (Cliente → API → Banco)

API REST
- Prefixo: `/api/`
- CRUD completo para:
  - Unidades
  - Salas
  - Status
  - Bens
  - Categorias

Autenticação
- SessionAuthentication
- BasicAuthentication

Regras de acesso
- GET: público
- POST / PUT / PATCH / DELETE: requer autenticação

Login via API
- `POST /api/login/`
- Cria sessão Django


7) Validações e regras de integridade

Garantidas pelo model
- `Bem.nome` é único
- `Bem.tombo` é único
- Categoria não pode ser excluída se houver Bem associado (PROTECT)
- Excluir Unidade ou Sala exclui Bens associados (CASCADE)

Garantidas pelo formulário
- Uso de `ModelForm`
- Campos explícitos: nome, tombo, categoria, unidade, sala
- Padronização visual com Bootstrap (`form-control`)


8) Dados sensíveis e riscos técnicos

- Serializers da API usam `fields="__all__"`
- Autenticação Basic exige HTTPS em produção
- Login de sessão depende de configuração correta de cookies e CSRF
- Deleções em cascata podem causar perda de dados se não houver confirmação adequada no frontend

---


