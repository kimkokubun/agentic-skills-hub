---
name: spring-boot-observability
description: Use ao configurar ou revisar observabilidade em Spring Boot — Actuator, health checks e probes do Kubernetes, métricas com Micrometer/Prometheus, tracing distribuído com Micrometer Tracing/OpenTelemetry, logging estruturado e correlação, Observation API e SLOs.
---

# Observabilidade em Spring Boot

Os três sinais (logs, métricas, traces) devem compartilhar o mesmo `traceId`.

## Dependências

- `spring-boot-starter-actuator`
- Métricas: `micrometer-registry-prometheus` (ou `micrometer-registry-otlp`)
- Tracing: Boot 4 → `spring-boot-starter-opentelemetry`; Boot 3.x → `micrometer-tracing-bridge-otel` + `opentelemetry-exporter-otlp`.
  - **Armadilha no upgrade 3→4:** a autoconfiguração de tracing foi movida para módulos separados; sem o starter certo, as observations não viram spans e **nenhum erro aparece no startup**. Verifique se spans chegam ao backend após o upgrade.

## Configuração base

```properties
management.endpoints.web.exposure.include=health,info,prometheus
management.server.port=8081
management.endpoint.health.probes.enabled=true
management.observations.key-values.application=${spring.application.name}
management.metrics.distribution.percentiles-histogram.http.server.requests=true
management.tracing.sampling.probability=0.1          # 1.0 só em dev
management.otlp.tracing.endpoint=http://otel-collector:4318/v1/traces

logging.structured.format.console=ecs                 # Boot 3.4+: ecs | logstash | gelf
```

## Health e probes

- `livenessProbe` → `/actuator/health/liveness`; `readinessProbe` → `/actuator/health/readiness`.
- **Liveness não deve checar dependências externas** (banco fora derrubaria todos os pods em cascata). Dependências entram só no grupo de readiness, e com cuidado:
  `management.endpoint.health.group.readiness.include=readinessState,db`
- Use `startupProbe` para apps com startup lento em vez de aumentar o `initialDelaySeconds` da liveness.

## Logging

- JSON estruturado em produção (nativo no Boot 3.4+); texto legível em dev.
- `traceId`/`spanId` são incluídos automaticamente no MDC com tracing ativo.
- Logue eventos de negócio com contexto (IDs), não payloads inteiros. Nunca logue tokens, senhas, PII.
- SLF4J com placeholders (`log.info("Order {} placed", id)`), sem concatenação.
- Nível INFO em produção; ajuste em runtime via `/actuator/loggers` (protegido) quando necessário.

## Métricas

- Use a **Observation API** para instrumentar código próprio uma única vez e obter métrica + trace:

```java
@Observed(name = "orders.place", contextualName = "place-order")
public OrderResult place(PlaceOrderCmd cmd) { ... }
```
  (requer `ObservedAspect`/AOP; não anote métodos já instrumentados como controllers e repositórios — gera duplicatas.)
- Métricas de negócio com `MeterRegistry` (`Counter`, `Timer`, `DistributionSummary`).
- **Cardinalidade baixa** em tags de métricas: nunca userId, orderId, URL crua. IDs vão para traces (high-cardinality key-values), não para métricas.
- Monitore RED (Rate, Errors, Duration) por endpoint e USE (pool Hikari, executores, GC, heap).

## Propagação de contexto

- Executores `@Async`/`TaskExecutor` precisam propagar contexto: `spring.task.execution.propagate-context=true` (versões recentes) ou `ContextPropagatingTaskDecorator`.
- Use os builders auto-configurados (`RestClient.Builder`, `WebClient.Builder`, `KafkaTemplate` com observation habilitada) — instâncias criadas com `new` não propagam trace.

## SLOs e alertas

- Defina SLOs por jornada (ex.: 99,9% das requisições `POST /orders` < 300 ms) e alerte por burn rate, não por limiar de CPU.
- Dashboards: latência p50/p95/p99, taxa de erro 5xx, saturação do pool de conexões, pausas de GC.

## Build info

- `spring-boot-maven-plugin` goal `build-info` + `git-commit-id-maven-plugin` → `/actuator/info` mostra versão e commit em execução.

## Checklist

- [ ] Logs JSON com traceId; nada sensível em logs
- [ ] Liveness sem dependências externas
- [ ] Histogramas de latência HTTP + métricas Hikari
- [ ] Tags de métricas com cardinalidade baixa
- [ ] Spans chegando ao backend (validado após cada upgrade)
