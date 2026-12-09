# Sistema de Cursos API

API REST acadêmica (FIAP — Java Advanced) para gerenciamento de cursos e módulos.

## Tecnologias
- Java 21 · Spring Boot · Spring Data JPA · H2 · Maven · Lombok

## Estrutura
- Entidades `Curso` e `Modulo` com relacionamento JPA (`Curso` 1:N `Modulo`)
- Camadas controller → service → repository, com DTOs e mappers
- Validação com Bean Validation (inclui a validação customizada `@MultiploDeCinco`) e tratamento global de erros
- Banco H2 para desenvolvimento e testes

## Endpoints
- `POST /api/cursos` · `GET /api/cursos` · `GET /api/cursos/{id}` · `PUT /api/cursos/{id}` · `DELETE /api/cursos/{id}`
- `POST /api/modulos` · `GET /api/modulos` · `GET /api/modulos/{id}` · `PUT /api/modulos/{id}` · `DELETE /api/modulos/{id}`

## Como rodar
1. `mvn spring-boot:run`
2. API na porta 8080
