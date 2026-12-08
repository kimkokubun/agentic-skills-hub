---
name: spring-boot-resilience-performance
description: Use ao tratar resiliência e desempenho em Spring Boot — timeouts, retry, circuit breaker, bulkhead (Resilience4j ou @Retryable/@ConcurrencyLimit do Spring 7), virtual threads e seus riscos (pinning), cache, processamento assíncrono, mensageria idempotente, startup rápido (CDS/AOT) e escolha entre MVC e WebFlux.
---

# Resiliência e Desempenho

## Regra zero: toda chamada remota tem timeout

Banco, HTTP, broker, cache. Sem timeout, uma dependência lenta esgota threads/conexões e derruba o serviço (falha em cascata). Defina orçamentos: timeout do cliente < timeout de quem te chama.

## Padrões de resiliência

| Padrão | Uso | Cuidados |
|---|---|---|
| Retry | Falhas transitórias (503, timeout de conexão) | Só operações **idempotentes**; backoff exponencial + jitter; poucas tentativas (2–3). |
| Circuit breaker | Dependência degradada | Fallback real ou falha rápida com erro claro; métricas expostas. |
| Bulkhead / limite de concorrência | Isolar dependências | Essencial com virtual threads (não há pool de threads limitando). |
| Rate limiter | Proteger a si ou a terceiros | Preferir no gateway. |

- **Spring Framework 7 / Boot 4** traz resiliência nativa: `@EnableResilientMethods` + `@Retryable` e `@ConcurrencyLimit`. Para circuit breaker e configuração avançada use **Resilience4j** (`resilience4j-spring-boot3`/compatível) com configuração por instância em YAML.
- Não empilhe retries em todas as camadas (gateway + cliente + serviço = tempestade de retries). Retry num único ponto.

```yaml
resilience4j:
  circuitbreaker.instances.payments:
    sliding-window-size: 50
    failure-rate-threshold: 50
    wait-duration-in-open-state: 30s
  retry.instances.payments:
    max-attempts: 3
    wait-duration: 200ms
    enable-exponential-backoff: true
    retry-exceptions: [java.io.IOException]
```

## Virtual threads (Java 21+)

`spring.threads.virtual.enabled=true` (Boot 3.2+) — modelo síncrono simples com alta concorrência de I/O. A Netflix padronizou código síncrono + virtual threads e usa reativo apenas onde é estritamente necessário.

Riscos documentados em produção:
- **Pinning com `synchronized`** (JDK 21–23): a Netflix relatou instâncias travadas/timeouts porque virtual threads presos em `synchronized` (inclusive dentro de bibliotecas) esgotaram as threads carrier. **Corrigido no JDK 24 (JEP 491)** → use **Java 25 LTS**. Em JDK 21, troque `synchronized` em caminhos com I/O por `ReentrantLock` e monitore com `-Djdk.tracePinnedThreads` / evento JFR `jdk.VirtualThreadPinned`.
- **Concorrência ilimitada**: sem pool de threads, o gargalo vira pool de conexões, APIs downstream e memória. Limite explicitamente (`@ConcurrencyLimit`, bulkhead, Semaphore, pool Hikari com timeout curto).
- `ThreadLocal` pesados por thread viram muitos objetos; prefira `ScopedValue` em código novo.
- Não faça pool de virtual threads.

## MVC vs WebFlux

Padrão: **Spring MVC + virtual threads**. WebFlux só se o stack todo for não bloqueante e houver necessidade real (streaming, milhares de conexões longas). Misturar bloqueante em WebFlux é pior que ambos.

## Cache

- `@Cacheable` com Caffeine (local) ou Redis (distribuído). Sempre TTL e tamanho máximo.
- Chave explícita; cuidado com cache de dados por usuário/tenant (inclua na chave).
- Cache não substitui índice ou consulta correta — meça primeiro.
- Evite cache em entidades JPA gerenciadas; cache DTOs imutáveis.

## Assíncrono e mensageria

- `@Async` sempre com executor nomeado e configurado (nunca o padrão sem limites).
- Consumidores Kafka/Rabbit **idempotentes** (entrega at-least-once): deduplique por ID de mensagem/chave de negócio.
- Publicação confiável via outbox (Spring Modulith Event Publication Registry ou Debezium) — nunca dual-write banco + broker.
- Dead-letter topic/queue com alertas; retries com backoff no consumidor.
- Jobs agendados em múltiplas réplicas: ShedLock ou equivalente para evitar execução duplicada.

## Startup e memória (Kubernetes / escala rápida)

- **CDS/AOT cache** (Boot 3.3+ com JDK 21+; Project Leyden `-XX:AOTCache` no JDK 25) reduz startup significativamente sem as restrições de native image.
- GraalVM native image quando startup/memória forem críticos (serverless, CLIs); exige testar reflexão/proxies.
- Container: `-XX:MaxRAMPercentage=75`; requests de CPU realistas (JIT e GC precisam de CPU no startup).
- Lazy initialization global só se medir ganho; esconde erros de configuração até a primeira requisição.

## Medir antes de otimizar

- JFR em produção (overhead baixo), async-profiler para CPU/alocação, métricas Micrometer.
- Testes de carga (Gatling/k6) com cenários reais antes de releases críticos.

## Checklist

- [ ] Timeout em todo cliente remoto, coerente com o SLO
- [ ] Retry só em operação idempotente, em um único ponto
- [ ] Virtual threads com Java 24+ (ou pinning monitorado) e concorrência limitada
- [ ] Consumidores idempotentes + outbox + DLQ
- [ ] Jobs agendados com lock distribuído
