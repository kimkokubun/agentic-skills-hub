---
name: spring-boot-testing
description: Use ao escrever ou revisar testes em projetos Spring Boot — testes unitários, slices (@WebMvcTest, @DataJpaTest), integração com @SpringBootTest e Testcontainers (@ServiceConnection), MockMvcTester/RestTestClient, testes de módulo do Spring Modulith, testes de arquitetura e performance da suíte.
---

# Testes em Spring Boot

## Estratégia

| Tipo | Ferramenta | Quando |
|---|---|---|
| Unitário | JUnit 5 + AssertJ (+ Mockito só para colaboradores externos) | Regras de domínio, lógica pura. Sem Spring. |
| Slice web | `@WebMvcTest` + `MockMvcTester` | Contrato HTTP: status, validação, serialização, segurança. |
| Slice dados | `@DataJpaTest` + Testcontainers | Queries customizadas, mapeamento, constraints. |
| Módulo | `@ApplicationModuleTest` (Modulith) | Um módulo isolado com eventos. |
| Integração | `@SpringBootTest(webEnvironment = RANDOM_PORT)` + Testcontainers | Fluxos ponta a ponta críticos. |
| Arquitetura | `ApplicationModules.verify()`, ArchUnit | Sempre, no CI. |

## Regras

- **Banco real, não H2.** Use Testcontainers com a mesma engine/versão de produção. H2 mascara diferenças de SQL, locking e tipos.
- Use `@ServiceConnection` (Boot 3.1+) — sem `@DynamicPropertySource` manual:

```java
@TestConfiguration(proxyBeanMethods = false)
class TestcontainersConfig {
    @Bean @ServiceConnection
    PostgreSQLContainer postgres() { return new PostgreSQLContainer("postgres:17-alpine"); }
}
```
(Testcontainers 2.x / Boot 4: classe não genérica em `org.testcontainers.postgresql`. No 1.x use `PostgreSQLContainer<?>`.)

- Reaproveite o mesmo `TestcontainersConfig` no dev local: `SpringApplication.from(ShopApplication::main).with(TestcontainersConfig.class).run(args)`.
- `@MockitoBean`/`@MockitoSpyBean` substituem `@MockBean` (removido no Boot 4). Mocke apenas fronteiras externas (APIs de terceiros); para HTTP externo prefira WireMock.
- Monte dados de teste pela API pública/serviços do módulo, não por repositórios de outros módulos.
- Testes independentes de ordem; limpe estado (`@Sql`, truncate) ou use dados únicos por teste. Evite `@Transactional` em testes `RANDOM_PORT` (a transação do teste não envolve a requisição HTTP e cria falsos positivos).
- Testes de API com `MockMvcTester` (AssertJ) ou `RestTestClient` (Framework 7):

```java
@WebMvcTest(OrderController.class)
class OrderControllerTest {
    @Autowired MockMvcTester mvc;
    @MockitoBean OrdersApi orders;

    @Test
    void rejectsInvalidPayload() {
        assertThat(mvc.post().uri("/api/orders").contentType(APPLICATION_JSON).content("{}"))
            .hasStatus(HttpStatus.BAD_REQUEST)
            .bodyJson().extractingPath("$.title").isEqualTo("Bad Request");
    }
}
```

- Teste segurança explicitamente: endpoint sem token → 401, papel errado → 403 (`spring-security-test`, `with(jwt())`).
- Eventos de módulo: `Scenario` do Modulith (`scenario.stimulate(...).andWaitForEventOfType(...)`); para assincronia genérica use Awaitility, nunca `Thread.sleep`.

## Velocidade da suíte

- O cache de contexto é a maior alavanca: padronize uma classe base de integração; cada combinação diferente de `@MockitoBean`/properties cria um novo contexto.
- Containers compartilhados (estáticos / singleton) entre classes; considere `testcontainers.reuse.enable=true` localmente.
- Rode testes em paralelo por classe quando o estado for isolado.

## Qualidade

- Cobertura mínima com JaCoCo no `verify` (ex.: 80% de linhas) — como piso, não meta.
- Mutation testing (PIT) no domínio crítico.
- Nomeie testes pelo comportamento (`rejectsOrderWhenStockIsInsufficient`).

## Checklist

- [ ] Nenhum H2; Testcontainers com `@ServiceConnection`
- [ ] `@MockitoBean` só em fronteiras externas
- [ ] Testes de 401/403 para endpoints protegidos
- [ ] `ModularityTest` + ArchUnit no CI
- [ ] Número de contextos Spring distintos sob controle
