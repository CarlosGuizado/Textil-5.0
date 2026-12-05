# Constituição do Projeto Têxtil 5.0

## Princípios fundamentais

### I. Desenvolvimento orientado a requisitos aprovados

Toda implementação deve estar fundamentada em requisitos e especificações aprovados pelo Product Owner.

- Não presumir regras de negócio.
- Não inventar comportamentos, campos, entidades ou relacionamentos.
- Não ampliar o escopo por iniciativa própria.
- Não implementar funcionalidades sem autorização.
- Dúvidas e ambiguidades devem ser identificadas e esclarecidas antes de decisões que afetem o comportamento do sistema.

### II. Arquitetura simples e sustentável

A arquitetura deve atender às necessidades comprovadas do projeto, priorizando simplicidade, baixo acoplamento e alta coesão.

- Aplicar SOLID, DRY e KISS quando pertinentes.
- Evitar abstrações, camadas e componentes desnecessários.
- Não antecipar funcionalidades futuras.
- Justificar decisões arquiteturais relevantes.
- Preservar a estrutura existente sempre que tecnicamente adequado.

### III. Padrões tecnológicos e compatibilidade

A stack principal do projeto é:

- Python.
- Django.
- PostgreSQL.
- Git e GitHub.
- GitHub Spec Kit.

O desenvolvimento deve seguir os padrões oficiais e as versões compatíveis das tecnologias adotadas.

- Utilizar padrões oficiais do Django.
- Seguir PEP 8 para código Python.
- Não substituir tecnologias definidas sem aprovação.
- Não adicionar dependências sem justificativa técnica e aprovação.
- Verificar a estrutura e as dependências existentes antes de introduzir alterações.

### IV. Integridade e persistência dos dados

A integridade dos dados deve ser preservada em todas as alterações.

- Não criar tabelas, campos ou relacionamentos sem requisitos correspondentes.
- Utilizar migrations do Django para alterações estruturais.
- Preservar integridade referencial.
- Não executar operações destrutivas sem autorização.
- Preservar históricos e registros necessários às regras aprovadas.
- Não modificar diretamente estruturas controladas por migrations.

### V. Segurança desde a implementação

As decisões técnicas devem considerar os riscos de segurança pertinentes ao escopo.

- Proteger credenciais e informações sensíveis.
- Utilizar variáveis de ambiente adequadamente.
- Prevenir SQL Injection, XSS e CSRF.
- Aplicar autenticação e autorização conforme os requisitos.
- Validar entradas e tratar erros de forma segura.
- Não versionar credenciais ou dados sensíveis.

### VI. Testabilidade e qualidade

Toda alteração deve possuir validação técnica compatível com seu impacto.

- Criar e executar testes pertinentes às alterações.
- Verificar comportamento esperado e integridade dos dados.
- Avaliar tratamento de erros e possíveis regressões.
- Não declarar testes aprovados sem evidências.
- Registrar resultados, falhas e testes não executados.
- Preservar a rastreabilidade entre requisitos, implementação e testes.

### VII. Evolução controlada

O sistema deve evoluir de maneira incremental e rastreável.

- Manter compatibilidade com as decisões arquiteturais aprovadas.
- Avaliar impactos antes de modificar componentes existentes.
- Evitar refatorações paralelas não autorizadas.
- Não implementar antecipadamente funcionalidades futuras.
- Registrar decisões técnicas relevantes.
- Não realizar operações destrutivas ou alterações de histórico Git sem autorização.

## Tecnologias e restrições permanentes

A stack principal é Python, Django e PostgreSQL.

O Django REST Framework poderá ser utilizado somente quando houver necessidade técnica justificada e aprovação.

Novas tecnologias, serviços externos, integrações e dependências devem ser avaliados e aprovados antes de sua adoção.

## Governança

O Product Owner é a autoridade responsável pelos requisitos, regras de negócio, prioridades e aprovações funcionais.

O responsável técnico define como implementar as necessidades aprovadas, respeitando esta Constituição.

A Constituição estabelece os princípios técnicos permanentes do projeto.

O arquivo `CLAUDE.md` estabelece os procedimentos operacionais e as instruções de trabalho do Claude Code, devendo respeitar esta Constituição.

Alterações nesta Constituição exigem justificativa, aprovação explícita e registro da mudança.

Em caso de conflito, os requisitos e as decisões funcionais aprovadas pelo Product Owner prevalecem sobre interpretações ou sugestões técnicas.

**Versão:** 1.0.0
**Ratificação:** Aprovada pelo Product Owner em 05/12/2026
**Última alteração:** 2026-12-05