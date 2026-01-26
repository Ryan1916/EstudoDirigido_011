BLOCO 5 — Fluxos do Frontend (SSR via Django Templates)

Este documento descreve a navegação e as telas do frontend renderizado pelo Django, com base nas URLs e Views dos apps `unidades`, `salas` e `bens`, além da `home`.



1) Tela inicial (Dashboard)

Rota
- `GET /`

View
- `core.views.home`

Template
- `templates/home.html` (extends `base.html`)

Conteúdo funcional comprovado
- Exibe um card de “Bem-vindo” / “SB Admin 2 no Django”.
- Não há, nesse template, listagens ou KPIs do domínio (apenas card demonstrativo).


2) Fluxo: Unidades

2.1 Listagem de Unidades
Rota
- `GET /unidades/`

View
- `UnidadeListView` (ListView)

Template
- `unidades/list.html`

Contexto
- `unidades` (lista paginada)
- Paginação: `paginate_by = 10`

Ações possíveis (confirmadas por rotas)
- Criar unidade: `GET /unidades/novo/`
- Editar unidade: `GET /unidades/editar/<pk>/`
- Excluir unidade: `GET /unidades/excluir/<pk>/`
- Abrir detalhe: `GET /unidades/<pk>/`


2.2 Detalhe de Unidade (Salas da Unidade)
Rota
- `GET /unidades/<pk>/`

View
- `UnidadeDetailView` (DetailView)

Template
- `unidades/detail.html`

Contexto
- `unidade` (objeto principal)
- `salas`: lista de salas da unidade selecionada  
  - obtida via `self.object.salas.all().order_by("nome")`
  - depende do relacionamento `Sala.unidade` com `related_name="salas"`

Significado do fluxo
- A tela de detalhe de uma unidade é, na prática, a porta de entrada para visualizar as **salas daquela unidade**.


2.3 CRUD de Unidade
Criar
- `GET/POST /unidades/novo/`
- View: `UnidadeCreateView` (CreateView)
- Template: `unidades/form.html`
- Contexto adicional: `titulo = "Nova unidade"`
- Pós-sucesso: redireciona para `unidades:list`

Editar
- `GET/POST /unidades/editar/<pk>/`
- View: `UnidadeUpdateView` (UpdateView)
- Template: `unidades/form.html`
- Contexto adicional: `titulo = "Editar unidade"`
- Pós-sucesso: redireciona para `unidades:list`

Excluir
- `GET/POST /unidades/excluir/<pk>/`
- View: `UnidadeDeleteView` (DeleteView)
- Template: `unidades/confirm_delete.html`
- Pós-sucesso: redireciona para `unidades:list`


3) Fluxo: Salas

3.1 Listagem de Salas
Rota
- `GET /salas/`

View
- `SalaListView` (ListView)

Template
- `salas/list.html`

Contexto
- `salas` (lista paginada)
- Paginação: `paginate_by = 10`
- Query otimizada: `select_related("unidade")`, ordenada por `nome`

Ações possíveis (confirmadas por rotas)
- Criar sala: `GET /salas/novo/`
- Editar sala: `GET /salas/<pk>/editar/`
- Excluir sala: `GET /salas/<pk>/excluir/`
- Abrir detalhe: `GET /salas/<pk>/`


3.2 Detalhe de Sala (Bens na Sala)
Rota
- `GET /salas/<pk>/`

View
- `SalaDetailView` (DetailView)

Template
- `salas/detail.html`

Contexto
- `sala` (objeto principal)
- `bens`: lista de bens filtrados pela sala atual
  - Query: `Bem.objects.filter(sala=self.object)`
  - Otimização: `select_related("sala", "unidade")`
  - Ordenação: `order_by("nome")`

Significado do fluxo
- O detalhe de sala é a tela que mostra quais bens estão alocados naquela sala.


3.3 CRUD de Sala
Criar
- `GET/POST /salas/novo/`
- View: `SalaCreateView` (CreateView)
- Template: `salas/sala_form.html`
- Pós-sucesso: `salas:list`

Editar
- `GET/POST /salas/<pk>/editar/`
- View: `SalaUpdateView` (UpdateView)
- Template: `salas/sala_form.html`
- Pós-sucesso: `salas:list`

Excluir
- `GET/POST /salas/<pk>/excluir/`
- View: `SalaDeleteView` (DeleteView)
- Template: `salas/sala_confirm_delete.html`
- Pós-sucesso: `salas:list`


4) Fluxo: Bens

4.1 Listagem de Bens
Rota
- `GET /bens/`

View
- `BemListView` (ListView)

Template
- `bens/list.html`

Contexto
- `bens` (lista paginada)
- Paginação: `paginate_by = 10`
- Query otimizada: `select_related("categoria", "unidade", "sala")`
- Ordenação: `order_by("nome")`

Ações possíveis (confirmadas por rotas)
- Criar bem: `GET /bens/novo/`
- Editar bem: `GET /bens/editar/<pk>/`
- Excluir bem: `GET /bens/excluir/<pk>/`


4.2 CRUD de Bem
Criar
- `GET/POST /bens/novo/`
- View: `BemCreateView` (CreateView)
- Template: `bens/form.html`
- Contexto adicional: `titulo = "Novo Bem"`
- Pós-sucesso: `bens:list`

Editar
- `GET/POST /bens/editar/<pk>/`
- View: `BemUpdateView` (UpdateView)
- Template: `bens/form.html`
- Contexto adicional: `titulo = "Editar Bem"`
- Pós-sucesso: `bens:list`

Excluir
- `GET/POST /bens/excluir/<pk>/`
- View: `BemDeleteView` (DeleteView)
- Template: `bens/confirm_delete.html`
- Pós-sucesso: `bens:list`


5) Jornada do usuário (encadeamento comprovado por código)

Fluxo principal por navegação de domínio:
1. Dashboard: `GET /`
2. Unidades: `GET /unidades/`
3. Detalhe da unidade (lista de salas): `GET /unidades/<pk>/`
4. Detalhe da sala (lista de bens): `GET /salas/<pk>/`
5. Alternativamente, acesso direto à listagem geral: `GET /bens/`


6) Observações técnicas relevantes

- Frontend é SSR (Django Templates). Não há frontend SPA separado.
- Paginação padrão usada em Unidades, Salas e Bens (`paginate_by = 10`).
- Views já aplicam `select_related` em Salas e Bens para reduzir queries.
