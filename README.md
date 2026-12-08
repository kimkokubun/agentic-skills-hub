# agentic-skills-hub

Coleção de skills para agentes de código (Claude Code). Conjuntos: **Java moderno (17/21/25)** e **Spring Boot Enterprise**.

## Java moderno

| Skill | Cobre |
|---|---|
| [`java-modern`](skills/java-modern/SKILL.md) | Boas práticas gerais + referências por versão: [17](skills/java-modern/references/java-17.md), [21](skills/java-modern/references/java-21.md), [25](skills/java-modern/references/java-25.md) e [migração](skills/java-modern/references/migration.md) |

A skill detecta a versão alvo do projeto e só sugere recursos finais daquela versão (nada em preview).

## Skills Spring Boot Enterprise

Oito skills para Claude Code, cada uma carregada automaticamente pelo `description` quando o assunto aparece.

| Skill | Cobre |
|---|---|
| [`spring-boot-architecture`](skills/spring-boot-architecture/SKILL.md) | Package-by-feature, Spring Modulith, DI, eventos, ArchUnit |
| [`spring-boot-rest-api`](skills/spring-boot-rest-api/SKILL.md) | Controllers, validação, ProblemDetail, paginação, versionamento, RestClient |
| [`spring-boot-persistence`](skills/spring-boot-persistence/SKILL.md) | JPA/Hibernate, transações, N+1, OSIV, Flyway, HikariCP |
| [`spring-boot-testing`](skills/spring-boot-testing/SKILL.md) | Slices, Testcontainers + @ServiceConnection, MockMvcTester, Modulith |
| [`spring-boot-security`](skills/spring-boot-security/SKILL.md) | Resource Server JWT, autorização, segredos, Actuator, OWASP |
| [`spring-boot-observability`](skills/spring-boot-observability/SKILL.md) | Actuator, Micrometer, OpenTelemetry, logs estruturados, probes |
| [`spring-boot-resilience-performance`](skills/spring-boot-resilience-performance/SKILL.md) | Timeouts, Resilience4j, virtual threads, cache, mensageria, startup |
| [`spring-boot-config-deploy`](skills/spring-boot-config-deploy/SKILL.md) | @ConfigurationProperties, build, upgrades, containers, Kubernetes |

Alvo: Spring Boot 3.5+ / 4.x, Java 21+ (recomendado Java 25).

## Instalação

Por projeto: copie as pastas de `skills/` para `<projeto>/.claude/skills/`.
Global: copie as pastas de `skills/` para `~/.claude/skills/` (no Windows: `%USERPROFILE%\.claude\skills\`).

## Fontes

- OpenJDK — JEPs integradas no JDK 25 desde o 21: https://openjdk.org/projects/jdk/25/jeps-since-jdk-21
- OpenJDK — JDK 25: https://openjdk.org/projects/jdk/25
- InfoQ — Java 25 lançado: https://www.infoq.com/news/2025/09/java25-released
- Azul — guia de recursos do JDK 25: https://www.azul.com/blog/a-java-champions-guide-to-jdk-25-features/
- JSpecify: https://jspecify.dev
- OpenRewrite — receitas de migração Java: https://docs.openrewrite.org/recipes/java/migrate

- Spring Boot reference — Actuator/Observability: https://docs.spring.io/spring-boot/reference/actuator/observability.html
- Spring Modulith (Oliver Drotbohm): https://spring.io/blog/2022/10/21/introducing-spring-modulith
- SivaLabs agent skills (Siva Prasad Reddy): https://github.com/sivaprasadreddy/sivalabs-agent-skills
- piomin/claude-ai-spring-boot (Piotr Mińkowski): https://github.com/piomin/claude-ai-spring-boot
- Jeffallan/claude-skills — spring-boot-engineer: https://github.com/Jeffallan/claude-skills
- github/awesome-copilot — java-springboot: https://github.com/github/awesome-copilot
- Vlad Mihalcea — transações e OSIV: https://vladmihalcea.com/spring-transaction-connection-management/
- Vlad Mihalcea — N+1: https://vladmihalcea.com/n-plus-1-query-problem/
- Netflix DGS — virtual threads: https://netflix.github.io/dgs/advanced/virtual-threads
- InfoQ — caso Netflix de virtual threads/Tomcat: https://www.infoq.com/news/2024/08/netflix-performance-case-study
- VMware Tanzu — Netflix e Spring Boot 3: https://blogs.vmware.com/tanzu/how-netflix-increased-application-performance-with-spring-boot-3-and-java-17/
- ByteByteGo — How Netflix runs on Java: https://blog.bytebytego.com/p/how-netflix-runs-on-java
- arsy786/springboot-best-practices: https://github.com/arsy786/springboot-best-practices

## Licença

[MIT](LICENSE)
