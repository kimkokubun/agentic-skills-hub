---
name: spring-boot-persistence
description: Use ao trabalhar com banco de dados em Spring Boot — entidades JPA/Hibernate, Spring Data repositories, @Transactional, problema N+1, open-in-view, fetch, projeções, paginação, locking otimista, batch, migrações Flyway/Liquibase e pool HikariCP. Também ao investigar lentidão ou consultas excessivas.
---

# Persistência (JPA / Hibernate / Spring Data)

Baseado em grande parte nas recomendações de Vlad Mihalcea (High-Performance Java Persistence) e Thorben Janssen.

## Configuração base (copie para todo projeto)

```properties
# OSIV ligado por padrão = conexões presas durante a renderização e N+1 escondido
spring.jpa.open-in-view=false
spring.jpa.hibernate.ddl-auto=validate          # schema vem de migração, nunca do Hibernate
spring.jpa.show-sql=false                        # use logging/datasource-proxy, não stdout

spring.jpa.properties.hibernate.jdbc.batch_size=25
spring.jpa.properties.hibernate.order_inserts=true
spring.jpa.properties.hibernate.order_updates=true
spring.jpa.properties.hibernate.query.fail_on_pagination_over_collection_fetch=true
spring.jpa.properties.hibernate.connection.provider_disables_autocommit=true
spring.datasource.hikari.auto-commit=false
```

## Entidades

- `FetchType.LAZY` em **todas** as associações (`@ManyToOne`/`@OneToOne` são EAGER por padrão — mude).
- `@Enumerated(EnumType.STRING)`; tipos `java.time`; nomes de tabela/coluna explícitos.
- `@Version` para locking otimista em toda raiz de agregado; trate `OptimisticLockingFailureException` como 409.
- Auditoria com `@CreatedDate`/`@LastModifiedDate` + `@EnableJpaAuditing` numa `BaseEntity`.
- `equals/hashCode` baseados em ID de negócio ou ID gerado com cuidado (hashCode constante); **nunca** Lombok `@Data`/`@EqualsAndHashCode` em entidade.
- Construtor protegido sem argumentos para o JPA + factory/construtor público que valida invariantes.
- IDs: `SEQUENCE` com `allocationSize` > 1 (permite batch). `IDENTITY` desabilita batch de insert. TSID/UUIDv7 são boas opções ordenáveis.
- Prefira `@ManyToOne` unidirecional; `@OneToMany` bidirecional só quando a coleção for pequena e sempre gerenciada pelo pai. Evite `@ManyToMany` com `List` (use `Set`) ou modele a tabela de junção como entidade.

## Transações

- `@Transactional` na camada de **serviço**, nunca em controller ou repositório customizado.
- Leituras: `@Transactional(readOnly = true)` — desliga dirty checking e permite roteamento para réplica.
- Mantenha transações curtas: **nada de chamadas HTTP, envio de e-mail ou publicação em broker dentro da transação.** Use eventos após commit (`@TransactionalEventListener` / `@ApplicationModuleListener`).
- Self-invocation (`this.metodo()`) ignora o proxy — o `@Transactional` não se aplica.
- Exceções checked não fazem rollback por padrão; use exceções unchecked de domínio ou `rollbackFor`.

## Consultas e N+1

- Para leitura, retorne **projeções** (interface/record DTO) em vez de entidades: menos colunas, sem dirty checking.
- Resolva N+1 com `JOIN FETCH` ou `@EntityGraph` explícitos por caso de uso; não torne a associação EAGER.
- Paginação + fetch de coleção: pagine os IDs primeiro, depois busque as entidades com `JOIN FETCH ... WHERE id IN :ids` (a flag `fail_on_pagination_over_collection_fetch` impede o erro de paginação em memória).
- Nomes de métodos derivados curtos; consultas complexas em `@Query` JPQL/SQL nativo ou jOOQ/JdbcClient. Não lute com o ORM para relatórios — use SQL.
- Detecte N+1 nos testes: `datasource-proxy`/`hypersistence-utils` `SQLStatementCountValidator`, ou Hibernate statistics em testes de integração.

## Escrita em massa

- Batch habilitado (config acima) + `saveAll` em lotes; `flush()`/`clear()` periódico em loops grandes.
- Atualizações em massa: `@Modifying @Query("update ...")` ou JDBC; não carregue milhares de entidades para mudar um campo.

## Migrações

- Flyway (ou Liquibase) obrigatório; `ddl-auto=validate`.
- Migrações versionadas, imutáveis após merge, **compatíveis com a versão anterior da aplicação** (expand/contract) para permitir rolling deploy: adicione coluna → deploy → backfill → remova coluna antiga em release posterior.
- Índices grandes com `CREATE INDEX CONCURRENTLY` (PostgreSQL) em migração não transacional.

## Pool de conexões (HikariCP)

- Pool pequeno: comece em ~10 e meça. Pools grandes pioram a latência do banco.
- Com virtual threads, o pool vira o limitador natural de concorrência — dimensione de propósito e configure `connection-timeout` curto (ex.: 2–5 s) para falhar rápido.
- Exponha métricas do Hikari via Micrometer (automático com Actuator) e alerte em `hikaricp.connections.pending`.

## Checklist

- [ ] `open-in-view=false`, `ddl-auto=validate`, Flyway presente
- [ ] Todas as associações LAZY; `@Version` nas raízes
- [ ] Leituras via projeção e `readOnly = true`
- [ ] Nenhuma I/O externa dentro de transação
- [ ] Teste de contagem de queries nos endpoints críticos
