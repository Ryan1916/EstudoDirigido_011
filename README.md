PATRI-TECH — Execução Local do Sistema

Este documento descreve como executar o sistema localmente a partir do código-fonte.

---

Requisitos

- Python instalado
- Git instalado
- asgiref==3.11.0
- attrs==25.4.0
- Django==5.2.8
- djangorestframework==3.16.1
- drf-spectacular==0.29.0
- inflection==0.5.1
- jsonschema==4.26.0
- jsonschema-specifications==2025.9.1
- PyYAML==6.0.3
- referencing==0.37.0
- rpds-py==0.30.0
- sqlparse==0.5.3
- tzdata==2025.2
- uritemplate==4.2.0

---

1) Ambiente Virtual

O projeto utiliza ambiente virtual para isolamento de dependências.

Ativação do ambiente virtual

Git Bash (Windows):


python install -m venv venv

source venv/Scripts/activate

CMD / PowerShell (Windows):
venv\Scripts\activate


2) Instalação das dependências

Com o ambiente virtual ativo, instale as dependências do projeto:

pip install -r requirements.txt

Dependências principais

Django 5.2.8

Django REST Framework

drf-spectacular (Swagger / OpenAPI)

3) Execução do backend

O backend é um sistema Django monolítico.

Para iniciar o servidor de desenvolvimento:

python manage.py runserver


4) Porta e acesso local

O sistema sobe por padrão em:

http://127.0.0.1:8000/


Ao iniciar, o console exibe:

Django version: 5.2.8

Settings: projeto.settings

Development server ativo

5) Frontend

O frontend é renderizado pelo próprio Django utilizando:

Django Templates

Arquivos estáticos (SB Admin 2)

Não existe frontend separado (React/Vue/etc).