---
name: spring-boot-rest-api
description: Use ao criar ou revisar endpoints REST em Spring Boot (Spring MVC) — design de recursos, DTOs, validação com Bean Validation, tratamento de erros com ProblemDetail (RFC 9457), paginação, versionamento de API, idempotência, OpenAPI e clientes HTTP (RestClient / @HttpExchange).
---

# APIs REST em Spring Boot

## Controllers

- Controllers são finos: validam entrada, delegam para um serviço/facade, mapeiam para resposta. Zero regra de negócio.
- Request e response são **records separados**; nunca exponha entidades.
- Use `ResponseEntity` só quando precisar de status/headers dinâmicos; caso contrário `@ResponseStatus`.
- `POST` de criação retorna `201` com header `Location`.

```java
@RestController
@RequestMapping("/api/orders")
class OrderController {
    private final OrdersApi orders;
    OrderController(OrdersApi orders) { this.orders = orders; }

    @PostMapping
    ResponseEntity<OrderResponse> create(@Valid @RequestBody CreateOrderRequest req,
                                         UriComponentsBuilder uri) {
        var result = orders.place(req.toCmd());
        return ResponseEntity.created(uri.path("/api/orders/{id}").build(result.id()))
                             .body(OrderResponse.from(result));
    }

    @GetMapping("/{id}")
    OrderResponse get(@PathVariable OrderId id) { return OrderResponse.from(orders.get(id)); }
}
```

- Converta path/query params direto para value objects com `Converter<String, OrderId>` registrado como `@Component`.

## Validação

- `@Valid` no `@RequestBody`; constraints (`@NotBlank`, `@Size`, `@Positive`, `@Email`) nos records de request.
- Validação de **formato** na borda; **regras de negócio** no domínio (lançando exceções de domínio).
- Para `@RequestParam`/`@PathVariable`, o Spring 6.1+ valida automaticamente constraints nos parâmetros de método.

## Erros: ProblemDetail (RFC 9457)

```properties
spring.mvc.problemdetails.enabled=true
```

```java
@RestControllerAdvice
class GlobalExceptionHandler extends ResponseEntityExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    ProblemDetail notFound(ResourceNotFoundException ex) {
        var pd = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
        pd.setType(URI.create("https://api.acme.com/errors/not-found"));
        return pd;
    }

    @ExceptionHandler(DomainException.class)
    ProblemDetail domain(DomainException ex) {
        var pd = ProblemDetail.forStatusAndDetail(HttpStatus.UNPROCESSABLE_ENTITY, ex.getMessage());
        pd.setProperty("code", ex.code());
        return pd;
    }

    @ExceptionHandler(Exception.class)
    ProblemDetail unexpected(Exception ex) {
        log.error("Unexpected error", ex);           // detalhe completo só no log
        return ProblemDetail.forStatus(HttpStatus.INTERNAL_SERVER_ERROR); // nada interno vaza
    }
}
```

Regras: um único advice global; códigos de erro estáveis (`code`) para clientes; nunca retornar stack trace, SQL ou nome de classe; 400 validação, 404 inexistente, 409 conflito (ex.: `OptimisticLockException`), 422 regra de negócio.

## Paginação

- Nunca retorne coleção sem limite. Aceite `Pageable` com tamanho máximo (`spring.data.web.pageable.max-page-size=100`).
- Serialize páginas de forma estável: `@EnableSpringDataWebSupport(pageSerializationMode = VIA_DTO)` (não serialize `PageImpl` diretamente).
- Para feeds grandes/infinitos, prefira paginação por cursor/keyset (`Window`/`ScrollPosition` do Spring Data).

## Versionamento

- Spring Framework 7 / Boot 4 tem versionamento nativo:
  ```properties
  spring.mvc.apiversion.use.header=API-Version
  ```
  ```java
  @GetMapping(path = "/{id}", version = "1.1")
  ```
- Em versões anteriores, use prefixo de URI (`/api/v1`). Escolha uma estratégia por organização e documente.
- Mudanças aditivas (novos campos opcionais) não exigem nova versão; clientes devem ignorar campos desconhecidos.

## Idempotência e concorrência

- `POST` com efeitos financeiros/pedidos aceita header `Idempotency-Key`; persista chave + resposta e devolva a mesma resposta em repetição.
- Use `ETag`/`If-Match` (ou `@Version` exposto) para evitar lost updates em `PUT`/`PATCH`.

## Clientes HTTP

- Use `RestClient` (síncrono, ótimo com virtual threads) ou interfaces declarativas `@HttpExchange` (Boot 4: `@ImportHttpServices`). Evite `RestTemplate` em código novo e não adote WebFlux só para chamar APIs.
- **Sempre** configure connect/read timeout; injete o `RestClient.Builder` auto-configurado (ele já traz observabilidade/tracing).

```java
@Bean
RestClient paymentsClient(RestClient.Builder builder, PaymentsProperties props) {
    var settings = ClientHttpRequestFactorySettings.defaults()
        .withConnectTimeout(Duration.ofSeconds(2))
        .withReadTimeout(Duration.ofSeconds(5));
    return builder.baseUrl(props.baseUrl())
        .requestFactory(ClientHttpRequestFactoryBuilder.detect().build(settings))
        .build();
}
```

Resiliência (retry, circuit breaker) em `spring-boot-resilience-performance`.

## Documentação

- springdoc-openapi gerando OpenAPI a partir do código; publique a spec no CI e rode verificação de breaking changes (ex.: openapi-diff) em PRs.
- Desabilite Swagger UI em produção ou proteja-o.

## Checklist

- [ ] Records de request/response; nenhuma entidade na API
- [ ] `@Valid` em todo body; ProblemDetail com `code` estável
- [ ] Listas paginadas com limite máximo
- [ ] Timeouts em todo cliente HTTP
- [ ] Estratégia de versionamento definida; spec OpenAPI versionada
