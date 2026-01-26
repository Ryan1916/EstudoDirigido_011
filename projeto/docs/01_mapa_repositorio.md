BLOCO 1 — Mapa do Repositório (PATRI-TECH)

Este documento descreve a estrutura do repositório conforme o código real do projeto.


1) Estrutura de pastas (nível raiz)



Primeiros-passos-projeto/
├── bens/
│   ├── migrations/
│   ├── templates/
│   │   └── bens/
│   │       ├── list.html
│   │       ├── form.html
│   │       └── confirm_delete.html
│   ├── forms.py
│   ├── models.py
│   ├── urls.py
│   ├── views.py
│   └── admin.py
│
├── categorias/
│   ├── migrations/
│   ├── models.py
│   ├── serializers.py
│   └── admin.py
│
├── core/
│   ├── migrations/
│   ├── serializers.py
│   ├── urls.py
│   ├── views.py
│   ├── models.py
│   └── admin.py
│
├── inventario/
│   └── migrations/
│
├── salas/
│   ├── migrations/
│   ├── templates/
│   │   └── salas/
│   │       ├── list.html
│   │       ├── detail.html
│   │       ├── sala_form.html
│   │       └── sala_confirm_delete.html
│   ├── forms.py
│   ├── models.py
│   ├── urls.py
│   └── views.py
│
├── unidades/
│   ├── migrations/
│   ├── templates/
│   │   └── unidades/
│   │       ├── list.html
│   │       ├── detail.html
│   │       ├── form.html
│   │       └── confirm_delete.html
│   ├── forms.py
│   ├── models.py
│   ├── urls.py
│   └── views.py
│
├── usuarios/
│   └── migrations/
│
├── templates/
│   ├── base.html
│   ├── home.html
│   ├── swagger.html
│   └── partials/
│       ├── sidebar.html
│       ├── topbar.html
│       ├── footer.html
│       └── messages.html
│
├── static/
│   └── sb-admin-2/
│       ├── css/
│       ├── js/
│       ├── img/
│       └── vendor/
│
├── docs/
│   ├── 01_mapa_repositorio.md
│   ├── 02_modelo_dados.md
│   ├── 03_api_contract.md
│   ├── 04_fluxos_frontend.md
│   ├── 05_infraestrutura_deploy.md
│   ├── 06_arquitetura.md
│   └── 07_decisoes_abertas.md
│
├── venv/
│
├── db.sqlite3
├── manage.py
├── requirements.txt
└── README.md




2) Papel de cada pasta/arquivo

2.1 Backend (Django)
- `manage.py`  
  Ponto de entrada do Django para comandos (runserver, migrate, createsuperuser etc.).

- `projeto/`  
  Projeto Django (configuração global):
  - `settings.py` (configurações)
  - `urls.py` (rotas principais)
  - `asgi.py` / `wsgi.py` (interfaces para execução/serving do app)

- Apps Django (domínio do sistema):
  - `core/`
  - `bens/`
  - `categorias/`
  - `salas/`
  - `unidades/`
  - `usuarios/`
  - `inventario/`
  - `simulador/`

- `requirements.txt`  
  Dependências Python.

- `db.sqlite3`  
  Banco SQLite local (ambiente de desenvolvimento).

2.2 Frontend (SSR via Django Templates)
- `templates/` (templates globais):
  - `base.html` (layout base)
  - `home.html` (tela inicial)
  - `swagger.html` (página de documentação/visualização da API)
  - `partials/` (componentes reutilizáveis):
    - `topbar.html`, `sidebar.html`, `footer.html`, `messages.html`
  - templates específicos adicionais:
    - `templates/salas/detail.html`
    - `templates/unidades/detail.html`

- Templates dentro de apps (padrão Django):
  - `bens/templates/bens/` → `list.html`, `form.html`, `confirm_delete.html`
  - `categorias/templates/categorias/` → `list.html`, `form.html`, `confirm_delete.html`
  - `salas/templates/salas/` → `list.html`, `sala_form.html`, `sala_confirm_delete.html`
  - `unidades/templates/unidades/` → `list.html`, `form.html`, `confirm_delete.html`

2.3 Estáticos (UI / assets)
- `static/sb-admin-2/`  
  Pacote de assets do template SB Admin 2, contendo:
  - `css/`, `js/`, `img/`, `vendor/` (bootstrap, jquery, datatables, fontawesome, chart.js etc.)

- `startbootstrap-sb-admin-2-gh-pages.zip`  
  Artefato compactado do template StartBootstrap SB Admin 2 (além de já existirem assets extraídos em `static/`).

2.4 Ambiente local
- `venv/`  
  Ambiente virtual Python (Windows), contendo `Scripts/`, `Lib/site-packages/` e `pyvenv.cfg`.



3) Onde está o backend
- Backend Django está em: `projeto/`, `manage.py` e nos apps:
  `core/`, `bens/`, `categorias/`, `salas/`, `unidades/`, `usuarios/`, `inventario/`, `simulador/`.



4) Onde está o frontend
- Frontend é server-side rendered (Django Templates) e está em:
  - `templates/` (globais)
  - `*/templates/*` (templates por app)
- Assets estáticos em:
  - `static/` (principalmente `static/sb-admin-2/`)



5) Onde estão arquivos de configuração
- Configuração principal em `projeto/`:
  - `settings.py`, `urls.py`, `wsgi.py`, `asgi.py`



6) Onde estão arquivos relacionados a deploy
Confirmado no repositório:
- `projeto/wsgi.py` e `projeto/asgi.py` (interfaces para servir o app)
- `requirements.txt` (instalação de dependências)

Não encontrados no repositório (logo, não podem ser afirmados como parte do fluxo versionado):
- `Dockerfile`, `docker-compose.*`
- `Procfile`
- `.ebextensions/`
- pipelines em `.github/` (CI/CD)
- manifests de infraestrutura (Terraform/CloudFormation)

A infraestrutura e o processo de deploy deverão ser documentados no BLOCO 6 (AWS) a partir do ambiente real.



7) Observações (evidência de organização)
- Há padronização de CRUD via templates por app (list/form/delete).
- Há presença de `core/serializers.py`, indicando camada de serialização (relevante para API/Swagg
