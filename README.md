# Disponibilidade Service

O **Disponibilidade Service** gerencia os horarios permitidos para aulas e registra a disponibilidade dos docentes em cada semestre.

## Visao geral

O servico oferece uma API REST para:

- definir quais combinacoes de dia da semana e horario fazem parte da grade;
- cadastrar a disponibilidade de um docente;
- consultar, filtrar, atualizar, ativar e inativar registros;
- aplicar regras para evitar registros duplicados ou fora da grade ativa.

A aplicacao roda na porta `8088` e se registra no Eureka com o nome `disponibilidade-service`.

## Tecnologias utilizadas

- Java 21
- Spring Boot 4.1.2
- Spring Web MVC
- Spring Data JPA
- Hibernate
- Bean Validation
- PostgreSQL
- Spring Cloud Netflix Eureka Client
- Maven Wrapper
- Lombok

## Arquitetura

A aplicacao segue uma organizacao em camadas:

```text
Controller -> Service -> Repository -> PostgreSQL
     |
    DTO
     |
Exception Handler
```

- `controller`: recebe as requisicoes HTTP e encaminha os dados.
- `dto`: representa os dados de entrada e saida da API.
- `service`: concentra as regras de negocio.
- `model`: representa as entidades persistidas no banco.
- `repository`: fornece o acesso aos dados por meio do Spring Data JPA.
- `handler`: transforma excecoes em respostas HTTP padronizadas.
- `exception`: representa erros de regra de negocio.

```text
src/main/java/br/com/lotvs/disponibilidade_service/
├── controller/
├── dto/
├── exception/
├── handler/
├── model/
│   └── enums/
├── repository/
└── service/
```

## Como configurar

### 1. Instalar os requisitos

- JDK 21
- PostgreSQL
- Eureka Server em `http://localhost:8761/eureka`, caso o registro de microsservicos seja utilizado

### 2. Criar o banco

No PostgreSQL:

```sql
CREATE DATABASE disponibilidade;

\c disponibilidade

CREATE SCHEMA disponibilidade;
```

### 3. Configurar a aplicacao

A configuracao padrao esta em [application.yaml](src/main/resources/application.yaml):

```yaml
server:
  port: 8088

spring:
  application:
    name: disponibilidade-service
  datasource:
    url: jdbc:postgresql://localhost:5432/disponibilidade
    username: postgres
    password: admin
  jpa:
    hibernate:
      ddl-auto: update
    properties:
      hibernate:
        default_schema: disponibilidade

eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka
```

Em ambientes reais, evite manter a senha no arquivo. Utilize variaveis de ambiente:

```text
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/disponibilidade
SPRING_DATASOURCE_USERNAME=postgres
SPRING_DATASOURCE_PASSWORD=sua-senha
EUREKA_CLIENT_SERVICEURL_DEFAULTZONE=http://localhost:8761/eureka
SERVER_PORT=8088
```

O Hibernate esta configurado com `ddl-auto: update`, por isso cria ou atualiza as tabelas conforme as entidades da aplicacao.

## Como executar

No Windows:

```cmd
mvnw.cmd spring-boot:run
```

No Linux ou macOS:

```bash
./mvnw spring-boot:run
```

A API fica disponivel em:

```text
http://localhost:8088
```

Se o Eureka nao estiver disponivel, a aplicacao continua sendo iniciada localmente, pois no momento nao ha configuracao explicita para desabilitar o cliente Eureka.

## Regras de negocio

### Grade de horarios

A grade define quais combinacoes de dia e horario podem ser usadas.

- Nao permite cadastrar duas vezes, com status `ATIVO`, o mesmo dia e horario.
- Pode listar todos os itens ou filtrar por `ATIVO` ou `INATIVO`.
- Um item ja inativo nao pode ser inativado novamente.
- Um item ja ativo nao pode ser ativado novamente.

### Disponibilidade

Cada disponibilidade pertence a um docente em um semestre.

- A combinacao de dia e horario precisa existir e estar ativa na grade.
- Nao permite disponibilidade ativa duplicada para o mesmo docente, semestre, dia e horario.
- Uma disponibilidade inativa nao pode ser editada.
- Uma disponibilidade ja inativa nao pode ser inativada novamente.
- Uma disponibilidade ja ativa nao pode ser ativada novamente.
- O semestre deve usar o formato `AAAA.N`, por exemplo `2027.1`.

### Resposta de erros

Erros sao retornados em JSON. Exemplo de erro de validacao:

```json
{
  "timestamp": "2026-11-27T17:12:05.424",
  "status": 400,
  "message": "Erro de validacao",
  "errors": {
    "semestre": "semestre deve estar no formato AAAA.N (ex.: 2027.1)"
  }
}
```

Codigos comuns:

| Codigo | Significado |
|---|---|
| `200` | Requisicao realizada com sucesso |
| `201` | Registro criado |
| `400` | Dados invalidos ou dia/horario fora da grade ativa |
| `404` | Registro nao encontrado |
| `409` | Conflito de negocio ou registro duplicado |

## API

### Disponibilidades

Base:

```text
/api/v1/disponibilidades
```

| Metodo | Caminho | Descricao |
|---|---|---|
| `POST` | `/api/v1/disponibilidades` | Criar |
| `GET` | `/api/v1/disponibilidades` | Listar todas |
| `GET` | `/api/v1/disponibilidades?docenteId=123` | Filtrar por docente |
| `GET` | `/api/v1/disponibilidades?semestre=2027.1` | Filtrar por semestre |
| `GET` | `/api/v1/disponibilidades?docenteId=123&semestre=2027.1` | Filtrar pelos dois criterios |
| `GET` | `/api/v1/disponibilidades/{id}` | Buscar por ID |
| `PUT` | `/api/v1/disponibilidades/{id}` | Atualizar |
| `PATCH` | `/api/v1/disponibilidades/{id}/inativar` | Inativar |
| `PATCH` | `/api/v1/disponibilidades/{id}/ativar` | Ativar |

Exemplo de criacao:

```http
POST /api/v1/disponibilidades
Content-Type: application/json
```

```json
{
  "docenteId": 123,
  "semestre": "2027.1",
  "diaSemana": "SEGUNDA",
  "horario": "PRIMEIRO"
}
```

Exemplo de resposta:

```json
{
  "id": 1,
  "docenteId": 123,
  "semestre": "2027.1",
  "diaSemana": "SEGUNDA",
  "horario": "PRIMEIRO",
  "horarioInicio": "07:00:00",
  "horarioFim": "08:15:00",
  "dataCadastro": "2026-11-27",
  "status": "ATIVO"
}
```

### Grade de horarios

Base:

```text
/api/v1/grade-horarios
```

| Metodo | Caminho | Descricao |
|---|---|---|
| `POST` | `/api/v1/grade-horarios` | Criar |
| `GET` | `/api/v1/grade-horarios` | Listar todas |
| `GET` | `/api/v1/grade-horarios?status=ATIVO` | Filtrar por status |
| `GET` | `/api/v1/grade-horarios/{id}` | Buscar por ID |
| `PATCH` | `/api/v1/grade-horarios/{id}/inativar` | Inativar |
| `PATCH` | `/api/v1/grade-horarios/{id}/ativar` | Ativar |

Exemplo de criacao:

```http
POST /api/v1/grade-horarios
Content-Type: application/json
```

```json
{
  "diaSemana": "SEGUNDA",
  "horario": "PRIMEIRO"
}
```

Exemplo de resposta:

```json
{
  "id": 1,
  "diaSemana": "SEGUNDA",
  "horario": "PRIMEIRO",
  "horarioInicio": "07:00:00",
  "horarioFim": "08:15:00",
  "dataCadastro": "2026-11-27",
  "status": "ATIVO"
}
```

## Valores aceitos

### Dias da semana

```text
SEGUNDA
TERCA
QUARTA
QUINTA
SEXTA
SABADO
DOMINGO
```

### Horarios

| Nome | Inicio | Fim |
|---|---|---|
| `PRIMEIRO` | 07:00 | 08:15 |
| `SEGUNDO` | 08:25 | 09:40 |
| `TERCEIRO` | 09:50 | 11:05 |
| `QUARTO` | 11:15 | 12:20 |
| `QUINTO` | 13:30 | 14:45 |
| `SEXTO` | 14:55 | 16:10 |
| `SETIMO` | 17:00 | 18:15 |
| `OITAVO` | 19:00 | 21:30 |

### Status

```text
ATIVO
INATIVO
```

## Modelo de dados

### disponibilidade

| Campo | Tipo | Descricao |
|---|---|---|
| `id` | BIGINT | Identificador gerado |
| `docente_id` | BIGINT | Identificador do docente |
| `semestre` | VARCHAR(6) | Semestre no formato AAAA.N |
| `dia_semana` | ENUM em texto | Dia da semana |
| `horario` | ENUM em texto | Horario da aula |
| `data_cadastro` | DATE | Data de criacao |
| `status` | ENUM em texto | ATIVO ou INATIVO |

### grade_horario

| Campo | Tipo | Descricao |
|---|---|---|
| `id` | BIGINT | Identificador gerado |
| `dia_semana` | ENUM em texto | Dia da semana |
| `horario` | ENUM em texto | Horario da aula |
| `data_cadastro` | DATE | Data de criacao |
| `status` | ENUM em texto | ATIVO ou INATIVO |

## Testes

No Windows:

```cmd
mvnw.cmd test
```

No Linux ou macOS:

```bash
./mvnw test
```
