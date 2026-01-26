BLOCO 3 — Modelo de Dados Real (Django Models)

Fonte: `core/models.py` (código real do projeto).

---

1) Entidades existentes

O sistema possui as seguintes entidades (models Django):

- Unidade
- Sala
- Status
- Bem
- Categoria

---

2) Detalhamento por entidade

2.1 Unidade
Finalidade: representa uma unidade organizacional (ex.: escola/prédio).

Campos
- `nome` (CharField, máx 120) — obrigatório
- `endereco` (CharField, máx 200) — opcional (`blank=True`)

Representação (`__str__`)
- Retorna `nome`

Relacionamentos
- Possui relação 1:N com `Sala` via `Sala.unidade` (reverse: `unidade.salas`)
- Possui relação 1:N com `Bem` via `Bem.unidade` (reverse: `unidade.bens`)

---

2.2 Sala
Finalidade: representa uma sala vinculada a uma unidade.

Campos
- `unidade` (ForeignKey → Unidade) — obrigatório  
  - `on_delete=models.CASCADE`
  - `related_name="salas"`
- `nome` (CharField, máx 120) — obrigatório

Representação (`__str__`)
- Formato: `"<nome_da_unidade> - <nome_da_sala>"`

Relacionamentos e impactos
- Sala pertence a uma Unidade (N:1).
- Se a Unidade for excluída, todas as Salas vinculadas serão excluídas (`CASCADE`).

---

2.3 Status
Finalidade: status de um bem (ex.: disponível, em uso, baixado etc.).

Campos
- `nome` (CharField, máx 100) — obrigatório
- `descricao` (TextField) — opcional (`blank=True`)

Representação (`__str__`)
- Retorna `nome`

---

2.4 Bem
Finalidade: entidade central do patrimônio (bem patrimonial).

Campos
- `nome` (CharField, máx 200) — obrigatório
- `tombo` (CharField, máx 50) — obrigatório e único (`unique=True`)
- `unidade` (ForeignKey → Unidade) — obrigatório  
  - `on_delete=models.PROTECT`
  - `related_name="bens"`
- `sala` (ForeignKey → Sala) — opcional  
  - `null=True`, `blank=True`
  - `on_delete=models.SET_NULL`
- `status` (ForeignKey → Status) — opcional  
  - `null=True`, `blank=True`
  - `on_delete=models.SET_NULL`
- `criado_em` (DateTimeField) — preenchido automaticamente na criação (`auto_now_add=True`)
- `atualizado_em` (DateTimeField) — atualizado automaticamente em cada save (`auto_now=True`)

Representação (`__str__`)
- Formato: `"<nome> (<tombo>)"`

Relacionamentos e impactos
- Bem pertence a uma Unidade (N:1).
  - Unidade não pode ser deletada se houver Bem associado (`PROTECT`).
- Bem pode estar associado a uma Sala (N:1 opcional).
  - Se a Sala for deletada, o campo `sala` do Bem vira `NULL` (`SET_NULL`).
- Bem pode estar associado a um Status (N:1 opcional).
  - Se o Status for deletado, o campo `status` do Bem vira `NULL` (`SET_NULL`).

---

2.5 Categoria
Finalidade: categorização (descrita como entidade, mas sem vínculo direto no `Bem` neste arquivo).

Campos
- `nome` (CharField, máx 100) — obrigatório
- `descricao` (TextField) — opcional (`blank=True`)

Representação (`__str__`)
- Retorna `nome`

Observação importante
- No `core/models.py` fornecido, não existe relacionamento entre `Categoria` e `Bem`.
  - Se houver esse vínculo em outro app/model, deve ser documentado quando identificado.

---

3) Resumo de relacionamentos (cardinalidade)

- Unidade (1) —— (N) Sala
- Unidade (1) —— (N) Bem
- Sala (1) —— (N) Bem  [opcional no Bem]
- Status (1) —— (N) Bem [opcional no Bem]
- Categoria (1)  (n)Bem 

---

4) Regras de integridade (on_delete) relevantes

- `Sala.unidade`: `CASCADE`  
  Excluir Unidade exclui todas as Salas.

- `Bem.unidade`: `PROTECT`  
  Não permite excluir Unidade se existirem Bens associados.

- `Bem.sala`: `SET_NULL`  
  Excluir Sala não exclui Bem; apenas remove referência.

- `Bem.status`: `SET_NULL`  
  Excluir Status não exclui Bem; apenas remove referência.
