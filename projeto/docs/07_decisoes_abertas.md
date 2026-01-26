BLOCO 8 — Decisões em Aberto e Próximos Passos

Este documento registra pontos técnicos que não estão implementados no sistema no momento, mas que são relevantes para sua evolução futura

As decisões abaixo representam análises e possibilidades, não funcionalidades já existentes.


1) Identificação patrimonial (BarCode / QR Code / RFID)

Situação atual
- Os bens são identificados no sistema pelos campos:
  - `nome`
  - `tombo`
- Não há geração ou leitura de códigos físicos no sistema.

Decisão em aberto
- Avaliar a adoção de mecanismos de identificação física (QR Code, código de barras ou RFID) para facilitar:
  - inventário em campo
  - auditoria patrimonial
  - integração com dispositivos móveis

Impacto técnico
- Inclusão de novos campos no model `Bem`
- Ajustes em formulários, API e frontend
- Possível geração automática de códigos únicos


2) Escalabilidade

Situação atual
- Arquitetura monolítica Django
- Backend, frontend e API no mesmo serviço
- Banco de dados SQLite

Limitações
- SQLite não é indicado para múltiplos acessos simultâneos
- Arquitetura atual limita escalabilidade horizontal

Decisões em aberto
- Migração para banco de dados gerenciado (ex.: PostgreSQL)
- Avaliar separação entre frontend e API
- Uso de cache para dados mais acessados


3) Segurança

Situação atual
- Autenticação baseada em sessão e Basic Authentication
- GET público em grande parte da API
- Serializers expõem todos os campos dos models (`fields="__all__"`)

Riscos identificados
- Exposição automática de novos campos sensíveis
- Falta de controle de permissões por perfil de usuário

Decisões em aberto
- Implementar controle de acesso por grupos (ex.: gestor, professor, administrador)
- Avaliar autenticação por token (JWT)
- Revisar serializers para expor apenas campos necessários



4) Monitoramento e observabilidade

Situação atual
- Não há implementação de:
  - logs estruturados
  - métricas
  - monitoramento
  - alertas

Decisões em aberto
- Definir estratégia de logging
- Avaliar ferramentas de monitoramento em produção
- Criar métricas mínimas de saúde da aplicação

5) Mobile-first / uso em campo

Situação atual
- Interface baseada em SB Admin 2 (desktop-first)
- Não existe frontend mobile dedicado

Limitações
- Uso em inventário físico pode exigir melhor adaptação para dispositivos móveis

Decisões em aberto
- Adaptar templates para mobile-first
- Criar frontend mobile separado consumindo a API
- Avaliar uso de PWA ou aplicação móvel no futuro

