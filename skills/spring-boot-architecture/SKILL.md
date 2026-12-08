---
name: spring-boot-architecture
description: Use ao criar, estruturar ou refatorar uma aplicação Spring Boot enterprise — organização de pacotes (package-by-feature), módulos com Spring Modulith, camadas, DTOs vs entidades, injeção de dependência, eventos entre módulos e testes de arquitetura (ArchUnit). Também ao decidir entre monolito modular e microsserviços.
---

# Arquitetura Spring Boot Enterprise

Alvo: Spring Boot 3.5+/4.x, Java 21+ (prefira Java 25 LTS).

## Princípios

1. **Package-by-feature, não by-layer.** Cada pacote de topo é um módulo de negócio (bounded context), não `controller/`, `service/`, `repository/`.
2. **Monolito modular primeiro.** Comece com Spring Modulith; só extraia um microsserviço quando houver motivo concreto (escala independente, time independente, ciclo de deploy diferente). Microsserviço prematuro troca complexidade de código por complexidade distribuída.
3. **Encapsulamento por visibilidade.** Entidades, repositórios e implementações são package-private. Só a API do módulo é `public`.
4. **Domínio não conhece a web.** Controllers recebem/devolvem DTOs (records); entidades JPA nunca saem do módulo nem são serializadas em JSON.

## Estrutura recomendada

```
com.acme.shop
├── ShopApplication.java
├── config/                    # SecurityConfig, WebConfig, GlobalExceptionHandler
├── shared/                    # módulo OPEN: value objects comuns, utilitários
├── orders/
│   ├── OrdersApi.java         # facade pública do módulo (public)
│   ├── OrderPlaced.java       # evento de domínio publicado (public)
│   ├── api/                   # controllers + request/response records
│   └── domain/                # entidades, repositórios, serviços (package-private)
└── inventory/
    ├── InventoryApi.java
    └── domain/
```

Convenções de nome: `*Entity`, `*Request`/`*Response` (web), `*Cmd`/`*Query` (entrada de serviço), `*Result` (saída), `*Api` (facade do módulo). Value objects como `record` (`OrderId`, `Email`, `Money`).

## Injeção de dependência

- **Sempre construtor**, campos `final`. Nunca `@Autowired` em campo (dificulta teste e esconde dependências).
- Classe com mais de ~5 dependências é sinal de responsabilidade demais — divida.
- Prefira `@ConfigurationProperties` (record) a `@Value` espalhado. Veja `spring-boot-config-deploy`.

```java
@Service
class OrderService {
    private final OrderRepository orders;
    private final ApplicationEventPublisher events;

    OrderService(OrderRepository orders, ApplicationEventPublisher events) {
        this.orders = orders;
        this.events = events;
    }
}
```

## Comunicação entre módulos

- **Síncrona**: chame apenas a facade `*Api` do outro módulo — nunca o repositório dele.
- **Assíncrona (preferida para efeitos colaterais)**: publique eventos de domínio e consuma com `@ApplicationModuleListener` (transacional, assíncrono, após commit).
- Ative o **Event Publication Registry** do Modulith (`spring-modulith-starter-jdbc`) para que eventos sobrevivam a falhas (padrão outbox):

```properties
spring.modulith.events.jdbc.schema-initialization.enabled=true
spring.modulith.events.republish-outstanding-events-on-restart=true
```

```java
@Component
class InventoryOnOrderPlaced {
    @ApplicationModuleListener
    void on(OrderPlaced event) { /* reserva estoque */ }
}
```

- Para integração com outros serviços, externalize eventos (Kafka/RabbitMQ) com `@Externalized` ou outbox — nunca publique no broker dentro da transação do banco sem outbox (dual-write).

## Verificação de arquitetura (obrigatória no CI)

```java
class ModularityTest {
    static final ApplicationModules modules = ApplicationModules.of(ShopApplication.class);

    @Test void verifiesModularStructure() { modules.verify(); }

    @Test void writesDocs() { new Documenter(modules).writeDocumentation(); }
}
```

Complemente com ArchUnit (ou Taikai) para regras que o Modulith não cobre:
- nenhuma injeção por campo;
- controllers não acessam repositórios diretamente;
- entidades não aparecem em assinaturas de controllers;
- sem `java.util.Date`/`Calendar` (use `java.time`);
- sem chamada a método `@Transactional` da própria classe (self-invocation ignora o proxy).

## Anti-padrões a recusar

- Interface + `Impl` para todo serviço sem segunda implementação real.
- "Anemic god service" com dezenas de métodos de vários agregados.
- Pacote `utils` genérico crescendo sem dono.
- Repositório para entidade que não é raiz de agregado.
- Lombok `@Data` em entidade JPA (equals/hashCode/toString quebram lazy loading e Sets).
- Mapear entidade → JSON direto (vaza schema, causa lazy loading na serialização).

## Checklist de revisão

- [ ] Pacotes por funcionalidade; `ModularityTest` verde
- [ ] Tipos internos package-private
- [ ] Injeção por construtor em 100% dos beans
- [ ] DTOs como records na borda; entidades nunca expostas
- [ ] Efeitos colaterais entre módulos via eventos com publication registry
