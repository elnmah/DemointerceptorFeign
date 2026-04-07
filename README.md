# Demo

Exemplo de API Spring Boot + Kotlin com estrutura inspirada em arquitetura hexagonal, consumo de API externa via OpenFeign e propagacao de `correlationId` entre a requisicao HTTP de entrada e a chamada HTTP de saida.

## Stack

- Java 24
- Kotlin 2.2.21
- Spring Boot 4.0.6-SNAPSHOT
- Spring Web
- Spring Cloud OpenFeign
- Logback
- Gradle

## Objetivo

O projeto expoe endpoints HTTP e delega a regra de aplicacao para casos de uso. A integracao com API externa fica em um adaptador `outbound` usando Feign.

Tambem demonstra:

- interceptor HTTP de entrada
- propagacao automatica de `X-Correlation-Id`
- logging com `MDC`
- separacao entre `domain`, `application` e `adapter`

## Estrutura

```text
src/main/kotlin/com/example/demo
├── domain
│   ├── External.kt
│   └── HealthStatus.kt
├── application
│   ├── port
│   │   ├── input
│   │   └── output
│   └── service
├── adapter
│   ├── inbound/http
│   │   ├── controller
│   │   ├── dto
│   │   ├── interceptor
│   │   └── config
│   └── outbound/http/client
│       ├── config
│       ├── dto
│       └── interceptor
└── DemoApplication.kt
```

## Endpoints

### Health check

```http
GET /api/health
```

Resposta:

```json
{
  "service": "demo",
  "status": "UP"
}
```

### Chamada externa via Feign

```http
GET /api/external/posts/{id}
X-Correlation-Id: corr-123
```

Exemplo:

```bash
curl -H "X-Correlation-Id: corr-123" http://localhost:8081/api/external/posts/1
```

Resposta esperada:

```json
{
  "id": 1,
  "title": "...",
  "body": "..."
}
```

## Fluxo hexagonal

O endpoint externo segue este fluxo:

1. `ExternalController` recebe a requisicao HTTP.
2. A controller chama `GetExternalUseCase`.
3. `GetExternalService` executa o caso de uso.
4. `LoadExternalPort` abstrai a dependencia externa.
5. `JsonPlaceholderAdapter` implementa a porta de saida.
6. `JsonPlaceholderClient` faz a chamada HTTP usando Feign.

## Correlation ID

O header `X-Correlation-Id` nao precisa ser passado manualmente pela controller.

Fluxo:

1. `RequestLoggingInterceptor` le o header de entrada.
2. Se o header nao vier, um UUID e gerado.
3. O valor e salvo no `MDC` com a chave `correlationId`.
4. `CorrelationIdFeignInterceptor` le do `MDC`.
5. O Feign adiciona `X-Correlation-Id` na chamada externa.
6. O `logback-spring.xml` inclui `%X{correlationId}` no padrao de log.

Logs esperados:

```text
[CORRELATION_ID] inbound request correlationId=corr-123 method=GET path=/api/external/posts/1
[CORRELATION_ID] client adapter preparing external request correlationId=corr-123 postId=1
[CORRELATION_ID] feign interceptor propagated correlationId=corr-123 method=GET path=/posts/1
```

## Configuracao

Arquivo: [application.properties](C:/Users/User/OneDrive/Documentos/dev/demo/src/main/resources/application.properties)

```properties
server.port=8081
spring.application.name=demo
clients.json-placeholder.url=https://jsonplaceholder.typicode.com
```

Arquivo de log: [logback-spring.xml](C:/Users/User/OneDrive/Documentos/dev/demo/src/main/resources/logback-spring.xml)

## Como rodar

```bash
./gradlew bootRun
```

Aplicacao disponivel em:

```text
http://localhost:8081
```

## Como testar

Compilacao:

```bash
./gradlew compileKotlin
```

Testes:

```bash
./gradlew test
```

Existe um teste de integracao para validar a propagacao do `correlationId` ate o client Feign:

- [ExternalCorrelationIdIntegrationTest.kt](C:/Users/User/OneDrive/Documentos/dev/demo/src/test/kotlin/com/example/demo/adapter/inbound/http/ExternalCorrelationIdIntegrationTest.kt)

## Observacoes

- O projeto usa `Spring Boot 4.0.6-SNAPSHOT`, entao depende do repositorio snapshot da Spring.
- Em ambientes com OneDrive no Windows, o Gradle pode sofrer lock em arquivos do diretorio `build` durante `compileTestKotlin` ou `test`.
