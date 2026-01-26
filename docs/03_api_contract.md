BLOCO 4 — Contrato da API (OpenAPI / Swagger)

Este documento descreve os endpoints reais expostos pelo backend, bem como autenticação e permissões, com base no código do projeto.


1) Ferramentas de documentação (drf-spectacular)

O projeto expõe OpenAPI + UIs de documentação:

- OpenAPI Schema (JSON): `GET /api/schema/`
- Swagger UI: `GET /docs/` (usa o schema `api/schema/`)
- ReDoc: `GET /redoc/` (usa o schema `api/schema/`)

Configuração:
- `REST_FRAMEWORK["DEFAULT_SCHEMA_CLASS"] = drf_spectacular.openapi.AutoSchema`
- `SPECTACULAR_SETTINGS` define título, descrição e versão da API.


2) Base URL da API

A API está sob o prefixo:

- `/api/` → inclui `core.urls`

Portanto, os endpoints abaixo devem ser lidos como:

- `/api/<endpoint>/`


3) Autenticação e permissões (regras reais)

3.1 Autenticação disponível
O projeto usa autenticação do DRF baseada em:

- `SessionAuthentication`
- `BasicAuthentication`

Observação importante:
- Existe um endpoint de login via API (`POST /api/login/`) que realiza login de sessão (Django `login()`).

3.2 Permissões padrão
Por padrão, a API permite acesso público:

- `DEFAULT_PERMISSION_CLASSES = AllowAny`

Porém, várias views implementam regras específicas por método HTTP:

Regra aplicada nas APIs CRUD:
- GET: `AllowAny` (público)
- POST/PUT/PATCH/DELETE: `IsAuthenticated` (requer usuário autenticado)


4) Endpoints reais (CRUD + Login)

Abaixo estão os endpoints definidos em `core/urls.py`, com base nas views DRF utilizadas.

4.1 Unidades

`GET /api/unidades/`
- View: `UnidadeListCreate`
- Ação: Lista unidades
- Auth: Não exigida (AllowAny)

`POST /api/unidades/`
- View: `UnidadeListCreate`
- Ação: Cria unidade
- Auth: Exigida (IsAuthenticated)

`GET /api/unidades/<pk>/`
- View: `UnidadeDetail`
- Ação: Retorna detalhes de uma unidade
- Auth: Não exigida (AllowAny)

`PUT/PATCH /api/unidades/<pk>/`
- View: `UnidadeDetail`
- Ação: Atualiza unidade
- Auth: Exigida (IsAuthenticated)

`DELETE /api/unidades/<pk>/`
- View: `UnidadeDetail`
- Ação: Remove unidade
- Auth: Exigida (IsAuthenticated)

Serializer:
- `UnidadeSerializer` com `fields = "__all__"`.

4.2 Salas

`GET /api/salas/`
- View: `SalaListCreate`
- Ação: Lista salas
- Auth: Não exigida (AllowAny)

`POST /api/salas/`
- View: `SalaListCreate`
- Ação: Cria sala
- Auth: Exigida (IsAuthenticated)

`GET /api/salas/<pk>/`
- View: `SalaDetail`
- Ação: Detalhe de sala
- Auth: Não exigida (AllowAny)

`PUT/PATCH /api/salas/<pk>/`
- View: `SalaDetail`
- Ação: Atualiza sala
- Auth: Exigida (IsAuthenticated)

`DELETE /api/salas/<pk>/`
- View: `SalaDetail`
- Ação: Remove sala
- Auth: Exigida (IsAuthenticated)

Serializer:
- `SalaSerializer` com `fields = "__all__"`.


4.3 Status

`GET /api/status/`
- View: `StatusListCreate`
- Ação: Lista status
- Auth: Não exigida (AllowAny)

`POST /api/status/`
- View: `StatusListCreate`
- Ação: Cria status
- Auth: Exigida (IsAuthenticated)

`GET /api/status/<pk>/`
- View: `StatusDetail`
- Ação: Detalhe do status
- Auth: Não exigida (AllowAny)

`PUT/PATCH /api/status/<pk>/`
- View: `StatusDetail`
- Ação: Atualiza status
- Auth: Exigida (IsAuthenticated)

`DELETE /api/status/<pk>/`
- View: `StatusDetail`
- Ação: Remove status
- Auth: Exigida (IsAuthenticated)

Serializer:
- `StatusSerializer` com `fields = "__all__"`.


4.4 Bens

`GET /api/bens/`
- View: `BemListCreate`
- Ação: Lista bens patrimoniais
- Auth: Não exigida (AllowAny)

`POST /api/bens/`
- View: `BemListCreate`
- Ação: Cria bem patrimonial
- Auth: Exigida (IsAuthenticated)

`GET /api/bens/<pk>/`
- View: `BemDetail`
- Ação: Detalhe de bem
- Auth: Não exigida (AllowAny)

`PUT/PATCH /api/bens/<pk>/`
- View: `BemDetail`
- Ação: Atualiza bem
- Auth: Exigida (IsAuthenticated)

`DELETE /api/bens/<pk>/`
- View: `BemDetail`
- Ação: Remove bem
- Auth: Exigida (IsAuthenticated)

Serializer:
- `BemSerializer` com `fields = "__all__"`.


4.5 Categorias

`GET /api/categorias/`
- View: `CategoriaListCreate`
- Ação: Lista categorias
- Auth: Não exigida (AllowAny)

`POST /api/categorias/`
- View: `CategoriaListCreate`
- Ação: Cria categoria
- Auth: Exigida (IsAuthenticated)

`GET /api/categorias/<pk>/`
- View: `CategoriaDetail`
- Ação: Detalhe de categoria
- Auth: Não exigida (AllowAny)

`PUT/PATCH /api/categorias/<pk>/`
- View: `CategoriaDetail`
- Ação: Atualiza categoria
- Auth: Exigida (IsAuthenticated)

`DELETE /api/categorias/<pk>/`
- View: `CategoriaDetail`
- Ação: Remove categoria
- Auth: Exigida (IsAuthenticated)

Serializer:
- `CategoriaSerializer` com `fields = "__all__"`.


4.6 Login

`POST /api/login/`
- View: `api_login`
- Ação: Autentica usuário e cria sessão (Django login)
- Auth: Não exigida (AllowAny)
- Request JSON:
```json
{"username": "...", "password": "..."}
