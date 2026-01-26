BLOCO 6 — Infraestrutura e Deploy

Este documento descreve a infraestrutura e o processo de deploy do sistema com base nas evidências reais do ambiente em execução.


1) Infraestrutura

O sistema está hospedado em uma instância Amazon EC2 na AWS.

A aplicação é acessada por meio de um IP público associado à instância, utilizando a porta 8000:

http://18.230.110.55:8000/, (porém ele muda a cada vez que subimos a aplcação)

Backend e frontend são servidos pela mesma aplicação Django.


2) Execução da aplicação

A aplicação Django está sendo executada diretamente no servidor por meio do comando:

python manage.py runserver

Esse comando utiliza o servidor de desenvolvimento do Django, sendo adequado para testes e validações funcionais, mas não recomendado para ambientes de produção em larga escala.

s

3) Banco de dados

O sistema utiliza o banco de dados SQLite.

O arquivo de banco (`db.sqlite3`) está armazenado localmente na instância EC2 e é acessado diretamente pela aplicação Django.



4) Processo de deploy

O processo de deploy foi realizado manualmente da seguinte forma:

- Acesso ao servidor via SSH
- Clonagem do repositório utilizando `git clone`
- Execução direta da aplicação Django no servidor

Não há pipeline de CI/CD configurado no momento.

