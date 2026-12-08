---
name: spring-boot-config-deploy
description: Use ao lidar com configuração, build e deploy de aplicações Spring Boot — @ConfigurationProperties, profiles e ambientes, Maven/Gradle, qualidade no build, imagens de container (Buildpacks/Jib/Dockerfile em camadas), Kubernetes (probes, graceful shutdown, recursos), Docker Compose para dev local e upgrades de versão do Spring Boot.
---

# Configuração, Build e Deploy

## Configuração

- Configuração tipada e validada com records:

```java
@ConfigurationProperties("payments")
@Validated
record PaymentsProperties(@NotNull URI baseUrl,
                          @NotNull Duration timeout,
                          @DefaultValue("3") int maxRetries) {}
```
  Habilite com `@ConfigurationPropertiesScan`. Falha no startup se inválido (fail fast). Adicione `spring-boot-configuration-processor` para autocomplete/metadata.
- Uma imagem, vários ambientes: diferenças só via variáveis de ambiente / ConfigMap / secrets (12-factor). Nada de build por ambiente.
- Profiles para **ambiente de execução** (`local`, `test`) — não para feature flags nem para cada cliente. Evite `prod` cheio de lógica condicional.
- Não use `@Value` espalhado; não leia `System.getenv` no código.
- Feature flags com ferramenta dedicada (OpenFeature/Unleash/LaunchDarkly), não com profiles.

## Build

- Herde do `spring-boot-starter-parent` (ou BOM) e **não fixe versões** de dependências gerenciadas pelo Boot.
- Gradle ou Maven com wrapper commitado; build reproduzível.
- Portões de qualidade no CI: formatação (Spotless + Palantir/Google Java Format), Error Prone/NullAway ou JSpecify (Boot 4 adota anotações JSpecify), testes, cobertura (JaCoCo), ArchUnit/Modulith, scan de dependências.
- `build-info` + git commit id para rastrear o que está rodando.
- Renovate/Dependabot para manter Boot e dependências atualizados; atualize patch/minor continuamente — upgrades grandes acumulados são o maior custo (a Netflix tratou a migração para Boot 3 como projeto prioritário de plataforma).

## Upgrade de versão

- Use **OpenRewrite** (`rewrite-spring` recipes, ex.: `UpgradeSpringBoot_4_0`) para automatizar migrações.
- `spring-boot-properties-migrator` (runtime, temporário) para detectar propriedades renomeadas.
- Leia as release notes/migration guide; pule de minor em minor se estiver muito atrás.

## Imagem de container

- Cloud Native Buildpacks (`spring-boot:build-image` / `bootBuildImage`) ou Jib: imagens em camadas, sem Dockerfile para manter. Se usar Dockerfile, use `jarmode=tools extract --layers` e multi-stage.
- Imagem base mínima com JRE (não JDK), usuário não root, tag imutável (digest/commit SHA), nunca `latest`.
- Ative CDS/AOT cache para startup rápido (ver `spring-boot-resilience-performance`).

## Kubernetes

```properties
server.shutdown=graceful                                    # padrão desde 3.4
spring.lifecycle.timeout-per-shutdown-phase=20s
management.endpoint.health.probes.enabled=true
```

- `terminationGracePeriodSeconds` > timeout de shutdown; adicione `preStop` com pequeno sleep para o load balancer remover o pod antes de parar de aceitar conexões.
- Probes: liveness/readiness/startup (detalhes em `spring-boot-observability`).
- Requests/limits de memória iguais; CPU request realista; `-XX:MaxRAMPercentage`.
- Várias réplicas + PodDisruptionBudget; migrações de banco compatíveis com rolling update (expand/contract).
- Rodar migrações Flyway como Job/initContainer separado em sistemas com muitas réplicas, em vez de em cada pod.

## Desenvolvimento local

- `spring-boot-docker-compose` (scope runtime/optional): sobe `compose.yaml` com Postgres, Redis, Kafka, Grafana LGTM automaticamente e conecta via service connections.
- Alternativa: Testcontainers em dev (`SpringApplication.from(...).with(TestcontainersConfig.class)`).
- DevTools só em dev.

## Checklist

- [ ] Propriedades em records `@ConfigurationProperties` validados
- [ ] Mesma imagem promovida entre ambientes
- [ ] CI com formatação, testes, arquitetura, cobertura e scan
- [ ] Imagem não root, tag imutável, em camadas
- [ ] Graceful shutdown + probes + PDB configurados
